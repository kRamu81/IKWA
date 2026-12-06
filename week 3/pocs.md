Bro, now I understand the complete workflow of your **Westbridge University Student Portal**. Your main requirement is that every student must see their own information, not another student's private records.

Your understanding is correct. This is called **user-based data isolation**.

## **1. Your 7 main dashboard pages**

| Page               | Purpose                                                   |
| ------------------ | --------------------------------------------------------- |
| 1. University Home | Latest tickets, My Open Tickets, Frequently Used Services |
| 2. Service Catalog | Browse services and submit a service request              |
| 3. My Requests     | View all requests submitted by the logged-in student      |
| 4. My Tickets      | View the logged-in student's ticket history               |
| 5. Knowledge Base  | Browse knowledge articles                                 |
| 6. Help & Support  | Get university support                                    |
| 7. My Profile      | View personal student information                         |

You also have standalone pages with the shared header and footer, such as the Request Form and confirmation page.

## **2. How user-based data security must work**

Example:

**Kanam Ramu — Admin / Creator**

Own records only in student views

- Can see tickets created under Kanam's user account.
- Can see requests submitted under Kanam's user account.
- Can see Kanam's profile information.

  **Vishal Jangid — Student**

  Own records only in student views
- Can see tickets created under Vishal's user account.
- Can see requests submitted under Vishal's user account.
- Can see Vishal's profile information.

  **Expected result**

Vishal cannot see Kanam's private tickets or requests. Kanam's admin privileges should be handled separately through authorized admin pages, not by exposing all student records in the student dashboard.

## **3. Expected request workflow**

**Student logs in**

Identify the authenticated ServiceNow user

**Service Catalog**

Choose a university service

**Request Form**

Submit the request with the logged-in user's identity

**Save Student Request**

student_name = authenticated user's sys_id

**Redirect to Service Catalog**

Show the updated catalog page

**Home / My Requests / My Tickets**

Display only the logged-in student's records

## **4. Rules we must verify across all widgets**

| Area               | Required behavior                                       |
| ------------------ | ------------------------------------------------------- |
| Request submission | Set `student_name` using `gs.getUserID()` on the server |
| My Open Tickets    | Filter by logged-in user                                |
| My Requests        | Filter by logged-in user                                |
| My Tickets         | Filter by logged-in user                                |
| My Profile         | Fetch only logged-in user's profile                     |
| ACLs               | Enforce record and field access on the server           |
| Admin access       | Separate authorized admin functionality                 |
| Knowledge Base     | Show articles according to intended article access      |

**Important:** A widget query alone is not sufficient security. We must also configure table and field ACLs so users cannot access other students' records through direct URLs or other interfaces.

## **5. Our review workflow**

I'll use this as the project-wide requirement while reviewing your seven main pages and two standalone pages.

We'll inspect each page and its widgets one by one. I won't change working functionality or design unnecessarily.

**Confirmed understanding:** Kanam's records belong to Kanam. Vishal's records belong to Vishal. Each student sees their own information, and authorized administrators have separate access according to their roles.

Page 1 is reviewed. I'll wait for your next page.
