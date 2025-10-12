# Voyage Chat Groups - Complete Documentation

## Overview
This document explains the **Voyage Association Models** and how to fetch voyage chat groups with bookings and members for a specific organization member.

---

## Database Models

### 1. **VoyageAssociationChatGroup**
Main chat group for a voyage/offering.

```javascript
{
  id: INTEGER (PK),
  offering_id: STRING(5),
  journey_port_id: INTEGER,
  group_order: INTEGER,
  created_at: BIGINT,
  updated_at: BIGINT
}
```

**Purpose:** Ek voyage ke liye chat group banata hai (usually per port).

---

### 2. **VoyageAssociation**
Links organizations with their tags and bookings to chat groups.

```javascript
{
  id: INTEGER (PK),
  chat_group_id: INTEGER (FK → voyage_association_chat_group),
  tag_id: BIGINT (FK → tags),
  org_id: BIGINT (FK → organizations),
  booking_id: STRING(12) (FK → bookings),
  bl_number: STRING (FK → booking_bl_for_shipper),
  is_active: BOOLEAN,
  created_at: BIGINT,
  updated_at: BIGINT
}
```

**Purpose:**
- Batata hai kaun sa organization kis tag ke saath chat group me hai
- Booking and BL number link karta hai

---

### 3. **VoyageAssociationMembers**
Actual members who can participate in the chat.

```javascript
{
  id: INTEGER (PK),
  chat_group_id: INTEGER (FK → voyage_association_chat_group),
  org_id: INTEGER,
  member_id: INTEGER,
  status: BOOLEAN,
  created_at: BIGINT,
  updated_at: BIGINT
}
```

**Purpose:**
- Chat group me specific members ko add karta hai
- Not all org members automatically included

---

## Relationship Diagram

```
Voyage/Offering (Ship Journey)
    ↓
VoyageAssociationChatGroup (Chat Group for this voyage)
    ↓
    ├─→ VoyageAssociation (Organizations + Tags + Bookings)
    │      ↓
    │   ┌──────────────────────┐
    │   │ org_id: 10           │ → Organization (ABC Company)
    │   │ tag_id: 5            │ → Tag (Shipping Agent)
    │   │ booking_id: BK001    │ → Booking
    │   │ bl_number: BL12345   │ → Bill of Lading
    │   │ chat_group_id: 1     │
    │   └──────────────────────┘
    │
    └─→ VoyageAssociationMembers (Members in this chat)
           ↓
        ┌──────────────────────┐
        │ org_id: 10           │ → ABC Company
        │ member_id: 101       │ → John (from OrgMember)
        │ chat_group_id: 1     │
        └──────────────────────┘
```

---

## How It Works

### Flow: org_id + member_id → Voyage Chat Groups

```
Input: org_id = 10, member_id = 101
    ↓
Step 1: Get Chat Group IDs
    SELECT chat_group_id FROM voyage_association_members
    WHERE org_id=10 AND member_id=101
    Result: [1, 5, 10]
    ↓
Step 2: Get Complete Details for Each Chat Group
    - Chat Group Info (voyage_association_chat_group)
    - Port Details (journey_ports, sea_ports)
    - Bookings (voyage_association)
        ├─ booking_id, bl_number
        ├─ org details
        ├─ tag details
        └─ members (per booking)
    ↓
Output: Complete Chat Groups Data with Bookings & Members
```

---

## Example Scenario

### Mumbai to Dubai Voyage

```
Step 1: Chat Group Created
VoyageAssociationChatGroup {
  id: 1,
  offering_id: "OFF123",
  journey_port_id: 5,  // Mumbai Port
  group_order: 1
}

Step 2: Organizations Added (with Tags and Bookings)
VoyageAssociation [
  {
    chat_group_id: 1,
    org_id: 10,     // ABC Shipping
    tag_id: 5,      // Shipping Agent
    booking_id: "BK001",
    bl_number: "BL12345"
  },
  {
    chat_group_id: 1,
    org_id: 20,     // XYZ Traders
    tag_id: 8,      // Buyer
    booking_id: "BK001",
    bl_number: "BL12345"
  }
]

Step 3: Members Added
VoyageAssociationMembers [
  {
    chat_group_id: 1,
    org_id: 10,     // ABC Shipping
    member_id: 101  // John
  },
  {
    chat_group_id: 1,
    org_id: 10,     // ABC Shipping
    member_id: 102  // Sarah
  },
  {
    chat_group_id: 1,
    org_id: 20,     // XYZ Traders
    member_id: 201  // Ali
  }
]
```

---

## SQL Query Implementation

### Final Optimized Query

```sql
-- Query with per-booking members
SELECT
  cg.id AS chat_group_id,
  cg.offering_id,
  cg.journey_port_id,
  cg.group_order,
  jp.operation_type,
  sp.name AS port_name,

  -- Bookings with nested members
  COALESCE(
    (
      SELECT JSON_AGG(booking_data ORDER BY (booking_data->>'booking_id'))
      FROM (
        SELECT DISTINCT ON (va2.booking_id, va2.bl_number)
          JSON_BUILD_OBJECT(
            'booking_id', va2.booking_id,
            'bl_number', va2.bl_number,
            'org_id', va2.org_id,
            'org_name', org2.org_name,
            'tag_id', va2.tag_id,
            'tag_name', t2.tag_name,
            'members', (
              -- Subquery to get all members in this chat group
              SELECT JSON_AGG(
                JSON_BUILD_OBJECT(
                  'member_id', vam2.member_id,
                  'org_id', vam2.org_id,
                  'user_id', om2.user_id,
                  'email', a2.email,
                  'first_name', u2.first_name,
                  'last_name', u2.last_name,
                  'designation', om2.designation_name,
                  'organization_name', org3.org_name
                )
              )
              FROM voyage_association_members vam2
              LEFT JOIN org_members om2 ON ...
              LEFT JOIN users u2 ON ...
              LEFT JOIN authentication a2 ON ...
              LEFT JOIN organizations org3 ON ...
              WHERE vam2.chat_group_id = cg.id
                AND vam2.status = true
                AND om2.user_id IS NOT NULL
            )
          ) as booking_data
        FROM voyage_association va2
        LEFT JOIN organizations org2 ON va2.org_id = org2.org_id
        LEFT JOIN tags t2 ON va2.tag_id = t2.tag_id
        WHERE va2.chat_group_id = cg.id
          AND va2.is_active = true
          AND va2.booking_id IS NOT NULL
          AND va2.bl_number IS NOT NULL
        ORDER BY va2.booking_id, va2.bl_number, va2.id
      ) bookings_subquery
    ),
    '[]'
  ) AS bookings

FROM voyage_association_chat_group cg
LEFT JOIN journey_ports jp ON cg.journey_port_id = jp.journey_port_id
LEFT JOIN sea_ports sp ON jp.port_id = sp.unloc

WHERE cg.id IN (
  SELECT DISTINCT chat_group_id
  FROM voyage_association_members
  WHERE org_id = $1
    AND member_id = $2
    AND status = true
)
AND cg.journey_port_id IS NOT NULL

ORDER BY cg.group_order
```

---

## Response Format

```json
[
  {
    "chat_group_id": 345,
    "offering_id": "BQYW1",
    "journey_port_id": 7576,
    "group_order": 3,
    "operation_type": "unload",
    "port_name": "AMALFI",

    "bookings": [
      {
        "booking_id": "BK001",
        "bl_number": "BL12345",
        "org_id": 10,
        "org_name": "ABC Shipping",
        "tag_id": 5,
        "tag_name": "Shipping Agent",
        "members": [
          {
            "member_id": 101,
            "org_id": 10,
            "user_id": 1,
            "email": "john@example.com",
            "first_name": "John",
            "last_name": "Doe",
            "designation": "admin",
            "organization_name": "ABC Shipping"
          },
          {
            "member_id": 102,
            "org_id": 10,
            "user_id": 2,
            "email": "sarah@example.com",
            "first_name": "Sarah",
            "last_name": "Smith",
            "designation": "manager",
            "organization_name": "ABC Shipping"
          }
        ]
      },
      {
        "booking_id": "BK002",
        "bl_number": "BL67890",
        "org_id": 20,
        "org_name": "XYZ Traders",
        "tag_id": 8,
        "tag_name": "Buyer",
        "members": [
          {
            "member_id": 201,
            "org_id": 20,
            "user_id": 5,
            "email": "ali@example.com",
            "first_name": "Ali",
            "last_name": "Khan",
            "designation": "employee",
            "organization_name": "XYZ Traders"
          }
        ]
      }
    ]
  }
]
```

---

## Key Features

✅ **Per-booking structure** - Har booking ka apna data
✅ **Nested members** - Booking ke andar members array
✅ **Organization details** - org_id, org_name per booking
✅ **Tag information** - tag_id, tag_name per booking
✅ **Complete member info** - email, name, designation, organization
✅ **Journey port filtering** - Only valid ports (WHERE journey_port_id IS NOT NULL)
✅ **Active filters** - is_active = true, status = true

---

## Issues Fixed

### Issue 1: Tags Not Showing
**Problem:** `tag_id` was null even when tags existed
**Solution:** Joined `voyage_association` table to get tags regardless of bookings

### Issue 2: Empty Bookings Array
**Problem:** Bookings were empty even when they existed
**Solution:** Removed strict booking_id requirement for chat group fetching

### Issue 3: "More than one row returned by subquery"
**Problem:** Multiple rows for same booking
**Solution:** Used `DISTINCT ON (booking_id, bl_number)` to ensure unique bookings

### Issue 4: Wrong Data Structure
**Problem:** All members were at chat group level, not per booking
**Solution:** Restructured to nest members inside each booking

---

## Important Notes

1. **Members are at chat group level** - All members of the chat group are shown in each booking's members array (since `voyage_association_members` doesn't have booking_id reference)

2. **Multiple bookings per chat group** - One chat group can have multiple bookings with different organizations and tags

3. **journey_port_id filter** - Chat groups without valid port are filtered out

4. **Active status** - Only active associations and members are included

---

---

# Part 2: Organization System Deep Dive

## Organization Model Overview

### Basic Structure

**Organization ka kya hai?**
Ek **company/business entity** jo apne members, tags, aur permissions manage karti hai.

```javascript
Organization {
  org_id: BIGINT (PK),
  org_name: STRING,
  org_logo: STRING,
  created_at: BIGINT,
  updated_at: BIGINT
}
```

---

## Organization ↔ Member Relationship

### Database Models

#### 1. **Organization Model**
```javascript
Organization.hasMany(OrgMember, {
  foreignKey: "org_id",
  as: "org_members"
});
```

#### 2. **OrgMember Model (Bridge Table)**
```javascript
OrgMember {
  member_id: BIGINT (PK),
  org_id: BIGINT (FK → organizations),
  user_id: BIGINT (FK → users),
  designation_name: STRING,
  added_by: BIGINT (who added this member),
  created_at: BIGINT
}

OrgMember.belongsTo(Organization, {
  foreignKey: "org_id",
  as: "Organization"
});

OrgMember.belongsTo(User, {
  foreignKey: "user_id",
  as: "User"
});
```

#### 3. **User Model**
```javascript
User {
  user_id: BIGINT (PK),
  first_name: STRING,
  last_name: STRING,
  email: STRING,
  created_at: BIGINT
}
```

---

### Relationship Type: **Many-to-Many**

```
User (1) ←→ (*) OrgMember (*) ←→ (1) Organization

One User can belong to Multiple Organizations
One Organization can have Multiple Members
OrgMember = Bridge Table connecting them
```

---

### Real Example

```javascript
// User: John (user_id: 1)
// Creates Organization A (org_id: 1)

OrgMember {
  member_id: 101,
  org_id: 1,           // Organization A
  user_id: 1,          // John
  designation_name: "admin",
  added_by: 1          // Self-added
}

// John invites Sarah (user_id: 2) to Organization A

OrgMember {
  member_id: 102,
  org_id: 1,           // Organization A
  user_id: 2,          // Sarah
  designation_name: "manager",
  added_by: 1          // Added by John
}

// Sarah also joins Organization B (org_id: 2)

OrgMember {
  member_id: 103,
  org_id: 2,           // Organization B
  user_id: 2,          // Sarah
  designation_name: "employee",
  added_by: 5          // Added by someone else
}
```

**Result:** Sarah has **2 memberships** (member_id: 102, 103) in different organizations.

---

### Key Points

✅ **Many-to-Many relationship** between Users and Organizations
✅ One user can be member of **multiple organizations**
✅ One organization can have **multiple members**
✅ `OrgMember` is the **bridge table**
✅ Each membership has `designation_name` (role in that org)
✅ `added_by` tracks who invited/added the member
✅ First member (creator) has `added_by = user_id` (self-assigned)

---

## Invitation System

### How Users Join Organizations

#### **Step 1: Sending Invitation**

**Route:** `POST /org/send/invitation`

```javascript
// Request Body
{
  org_id: 1,
  email: "sarah@example.com",
  phone_number: "+91xxxxxxxxxx",
  designation: "manager",
  permissions: [...]
}

// Process:
1. Check if user already invited (prevent duplicates)
2. Create record in org_invitations table
   - Status: "send"
   - Valid for: 7 days
3. Send email with encrypted invitation link
```

**Creates:**
```javascript
OrgInvitation {
  invite_id: 501,
  org_id: 1,
  email: "sarah@example.com",
  designation: "manager",
  status: "send",
  invited_by: 1,  // John
  created_at: 1234567890
}
```

---

#### **Step 2: Accepting Invitation**

**Route:** `POST /org/invitation/response`

```javascript
// Request Body
{
  invite_id: 501,
  email: "sarah@example.com"
}

// Process:
1. Validate invitation link (7-day expiry check)
2. Check if user is registered (must exist in authentication table)
3. Verify invitation status (not already accepted)
4. Create OrgMember record (transaction)
5. Update invitation status to "accepted"
6. Assign permissions to member
```

**Creates:**
```javascript
OrgMember {
  member_id: 102,
  org_id: 1,
  user_id: 2,          // Sarah's user_id
  designation_name: "manager",
  added_by: 1          // John
}
```

---

#### **Step 3: Re-sending Invitation**

**Route:** `POST /org/invitation/re-send`

```javascript
// Updates status to "re-send"
// Sends new email with updated link
// Cannot resend if status is "accepted"
```

---

### Invitation Status Flow

```
send → re-send → accepted → removed from organization
```

---

## Tags in Organizations

### OrgTag Model

```javascript
OrgTag {
  org_tag_id: BIGINT (PK),
  org_id: BIGINT (FK → organizations),
  tag_id: BIGINT (FK → tags),
  is_verified: BOOLEAN
}

Organization.hasMany(OrgTag, {
  foreignKey: "org_id",
  as: "tags"
});
```

### Tag Model

```javascript
Tag {
  tag_id: BIGINT (PK),
  tag_name: STRING,  // "Shipping Agent", "Buyer", etc.
  tag_description: STRING,
  created_at: BIGINT
}
```

---

### How Tags Work

**Key Principle:** Tags are at **organization level**, NOT member level.

```
Organization
  ↓ hasMany
OrgTag
  ├─ Tag 1: "Shipping Agent"
  ├─ Tag 2: "Freight Forwarder"
  └─ Tag 3: "Customs Broker"
```

**One organization can have multiple tags.**

---

### Example

```javascript
// ABC Shipping Company (org_id: 1)

OrgTag [
  {
    org_tag_id: 1,
    org_id: 1,
    tag_id: 5,        // "Shipping Agent"
    is_verified: true
  },
  {
    org_tag_id: 2,
    org_id: 1,
    tag_id: 7,        // "Freight Forwarder"
    is_verified: true
  }
]
```

**Matlab:** ABC Company **dono tags** ke saath registered hai.

---

### Tags vs Member Permissions

#### **Tags = Organization Level**
Define what **features/services** the organization offers.

```
ABC Company Tags:
  - Shipping Agent
  - Freight Forwarder
```

#### **Permissions = Member Level**
Define what **each member can access** within those features.

```
John (Admin):
  - Shipping Agent → Full Access
  - Freight Forwarder → Full Access

Sarah (Manager):
  - Shipping Agent → Read + Write
  - Freight Forwarder → Read Only
```

---

### Permission Flow

```
Organization Tags
  ↓ (Define Available Features)
TagsMenuAssignment
  ↓ (Maps Tags to Menus/Features)
Member Permissions
  ↓ (Specific Access per Member)
Final Access Control
```

#### Detailed Flow:

```
Step 1: Organization Creates Account
  └─ Selects Tags: "Shipping Agent", "Freight Forwarder"

Step 2: System Fetches Default Menus
  TagsMenuAssignment:
    - Tag 5 (Shipping Agent) → Menu 10, 15, 20
    - Tag 7 (Freight Forwarder) → Menu 25, 30

Step 3: Member Joins Organization
  └─ Gets Default Permissions for all org tags

Step 4: Admin Can Customize Member Permissions
  └─ Can give/remove specific menu access
```

---

### Real Example: Permission Assignment

```javascript
// ABC Company (org_id: 1) has tags: [5, 7]

// When John joins:
Permission [
  { member_id: 101, org_id: 1, menu_id: 10, permission_value: 15 },  // Full
  { member_id: 101, org_id: 1, menu_id: 15, permission_value: 15 },  // Full
  { member_id: 101, org_id: 1, menu_id: 20, permission_value: 15 },  // Full
  { member_id: 101, org_id: 1, menu_id: 25, permission_value: 15 },  // Full
  { member_id: 101, org_id: 1, menu_id: 30, permission_value: 15 }   // Full
]

// When Sarah joins (as Manager):
Permission [
  { member_id: 102, org_id: 1, menu_id: 10, permission_value: 7 },   // Read+Write
  { member_id: 102, org_id: 1, menu_id: 15, permission_value: 7 },   // Read+Write
  { member_id: 102, org_id: 1, menu_id: 20, permission_value: 1 },   // Read Only
  { member_id: 102, org_id: 1, menu_id: 25, permission_value: 1 },   // Read Only
  { member_id: 102, org_id: 1, menu_id: 30, permission_value: 0 }    // No Access
]
```

**Permission Values:**
- `15` = Full Access (Read + Write + Delete + Execute)
- `7` = Read + Write + Execute
- `3` = Read + Write
- `1` = Read Only
- `0` = No Access

---

## Complete Query (Ek Saath Sab Kuch)

### Get All Organizations for a User

```javascript
async function getUserOrganizations(user_id) {
  const organizations = await db.OrgMember.findAll({
    where: { user_id },
    include: [
      {
        model: db.Organization,
        as: "Organization",
        include: [
          {
            model: db.OrgTag,
            as: "tags",
            include: [
              {
                model: db.Tag,
                as: "tag"
              }
            ]
          },
          {
            model: db.OrgContact,
            as: "contacts"
          }
        ]
      }
    ]
  });

  return organizations;
}
```

**Response:**
```json
[
  {
    "member_id": 101,
    "org_id": 1,
    "user_id": 1,
    "designation_name": "admin",
    "Organization": {
      "org_id": 1,
      "org_name": "ABC Shipping",
      "org_logo": "url...",
      "tags": [
        {
          "org_tag_id": 1,
          "tag_id": 5,
          "tag": {
            "tag_id": 5,
            "tag_name": "Shipping Agent"
          }
        },
        {
          "org_tag_id": 2,
          "tag_id": 7,
          "tag": {
            "tag_id": 7,
            "tag_name": "Freight Forwarder"
          }
        }
      ],
      "contacts": [...]
    }
  }
]
```

---

### Get All Members of an Organization

```javascript
async function getOrganizationMembers(org_id) {
  const members = await db.OrgMember.findAll({
    where: { org_id },
    include: [
      {
        model: db.User,
        as: "User",
        attributes: ['user_id', 'first_name', 'last_name', 'email']
      }
    ]
  });

  return members;
}
```

**Response:**
```json
[
  {
    "member_id": 101,
    "org_id": 1,
    "user_id": 1,
    "designation_name": "admin",
    "added_by": 1,
    "User": {
      "user_id": 1,
      "first_name": "John",
      "last_name": "Doe",
      "email": "john@example.com"
    }
  },
  {
    "member_id": 102,
    "org_id": 1,
    "user_id": 2,
    "designation_name": "manager",
    "added_by": 1,
    "User": {
      "user_id": 2,
      "first_name": "Sarah",
      "last_name": "Smith",
      "email": "sarah@example.com"
    }
  }
]
```

---

### Get Member Permissions

```javascript
async function getMemberPermissions(org_id, member_id) {
  const permissions = await db.Permission.findAll({
    where: {
      org_id,
      member_id
    },
    include: [
      {
        model: db.Menu,
        as: "menu",
        attributes: ['menu_id', 'menu_name', 'route']
      }
    ]
  });

  return permissions;
}
```

**Response:**
```json
[
  {
    "permission_id": 1001,
    "member_id": 101,
    "org_id": 1,
    "menu_id": 10,
    "permission_value": 15,
    "menu": {
      "menu_id": 10,
      "menu_name": "Manage Shipments",
      "route": "/shipments"
    }
  },
  {
    "permission_id": 1002,
    "member_id": 101,
    "org_id": 1,
    "menu_id": 15,
    "permission_value": 15,
    "menu": {
      "menu_id": 15,
      "menu_name": "Track Orders",
      "route": "/tracking"
    }
  }
]
```

---

## Tags in Organizations

### OrgTag Model
```javascript
{
  org_tag_id: BIGINT (PK),
  org_id: BIGINT (FK → organizations),
  tag_id: BIGINT (FK → tags),
  is_verified: BOOLEAN
}
```

### How Tags Work:
- **Tags are at organization level**, NOT member level
- One organization can have multiple tags
- Tags define what features/menus are available
- Tags determine default permissions for members
- Example tags: "Shipping Agent", "Freight Forwarder", "Buyer", "Seller"

### Permission Flow:
```
Organization Tags → Define Available Features
    ↓
Member Permissions → Determine What Each Member Can Access
```

---

## File Location

**Service File:** `org_api/src/services/chats/voyageOfferingChat.service.js`

**Function Name:** Uses the query to fetch voyage chat groups

**Parameters:**
- `org_id` (BIGINT) - Organization ID
- `member_id` (BIGINT) - Member ID

**Returns:** Array of chat groups with bookings and members

---

## Usage Example

```javascript
// Get all voyage chat groups for a member
const result = await db.sequelize.query(query, {
  bind: [org_id, member_id],
  type: db.Sequelize.QueryTypes.SELECT,
});

// Result will contain all chat groups where this member participates
// Each chat group has bookings array
// Each booking has members array
```

---

## Summary

**Simple Formula:**
```
org_id + member_id
  → voyage_association_members
    → chat_group_ids
      → Complete voyage details with bookings and members per booking
```

**Data Structure:**
```
Chat Group
  ├─ Basic Info (offering_id, journey_port_id, group_order)
  ├─ Port Details (operation_type, port_name)
  └─ Bookings Array
      └─ Each Booking Contains:
          ├─ Booking Info (booking_id, bl_number)
          ├─ Organization Info (org_id, org_name)
          ├─ Tag Info (tag_id, tag_name)
          └─ Members Array (all chat group members)
```

---

*Generated: 2025-10-12*
*Version: Final Optimized*
