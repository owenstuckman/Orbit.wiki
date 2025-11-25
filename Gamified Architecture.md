#gamified 



# System
---
basically everything, also most of it is circular / needs to be fixed 

```mermaid 

flowchart TD

B(Backend / Supabase) 
A(Frontend)

C(PM View) --> A
D(QC View) --> A
E(Enge View) --> A
F(Sales View) --> A

G(DB) --> B
H(Auth) --> B
I(Edge/Serverless) --> B


J(Project/Task View) --> G
K(File Storage) --> G
J --> |Stores submissions|K

L(PM AI/Calc Services) --> I
M(QC AI/Calc Services) --> I
N(Enge AI/Calc Services) --> I
O(Sales AI/Calc Services) --> I

C --> L
D --> M
E --> N
F --> O

C --> J
D--> J
E --> J
F --> J

G --> |Access management|H

```


Priority is the 'Project/ Task View', and then QC
# Stack
---

Svelte or Kotlin mpf
Supabase

# Frontend
---


# Backend
---
Completely serverless with supabase, gonna use RLS a ton.



## ERD
---
