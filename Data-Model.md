### Data Model
```
    USER {
        string uuid
        string username
        string password
        string email
        string gender
        string usecase
        string birthyear
        (snapps)
        (groups)
        (actions)
    }
    
    SNAPP {
        string uuid
        date date_created
        string location
        string author
	    int snappmapID
	    (actions)
    }
    
    SNAPPMAP {
        int id
        string name
        date time_start
        date time_end
        bool allow_roll
        (snapps)
    }
    
    GROUP {
        int id
        string name
        array snappmaps
        array admins
        string creator
        (users)
    }
    
    USER_GROUP {
		int userID
		int groupID
    }
    
     SNAPP_USER_ACTION {
	    int userID
		string snappID
		int actionID
     }
```
### Tables
There are tables for users, their snapps, the groups that they're in, and the snappmaps created by those groups. 
- The user table contains personal data like the user's name, email, and gender. 
- The snapp table has a unique id that also functions as its slug. It also holds important info like the author and the snappmap the snap was posted in. 
- The group table holds the name, creator, admins (people who can start snappmaps), and the snappmaps that belong to that group. 
- The snappmap table holds stuff like its own name, the deadline, and a variable that determines whether or not users can add pictures from their camera roll.
- The actions table would hold the different actions a user can perform on a snapp. Currently those are liking, throwing a tomato at it, and starring. 
- The user_group table would be a junction collection (https://directus.io/docs/guides/data-model/relationships#many-to-many-m2m) to link users to groups.
- The snapp_user_action table would hold records of every action a user has performed on a snapp.

### Relationships
One user can have many snapps (one to many)
One user can belong to many groups and groups can have many users (many to many)
One user can like many snapps and snapps can be liked by many users (many to many)
One snappmap can contain many snapps (one to many)
One group can contain many snappmaps (one to many)

### Vragen
- Hoe query ik hoeveel likes, dislikes en stars een SnappMap in totaal heeft?

### Mermaid (verouderd)
```mermaid
---
config:
  theme: redux-dark
  layout: elk
---
erDiagram
    SNAPPMAP ||--o{ SNAPP : contains
    GROUP ||--o{ SNAPPMAP : has
    GROUP ||--o{ USER : includes
    USER ||--o{ GROUP : creates
    SNAPP ||--|| USER : belongs_to
    USER {
        string id
        string username
        string password
        string email
        string gender
        string usecase
        string birthyear
        array snapps
        array stars
    }
    SNAPP {
        string uuid
        date date_created
        string location
        string author
        array likes
        array stars
        array tomatoes
    }
    SNAPPMAP {
        string id
        string name
        date time_start
        date time_end
        array snapps
        bool allow_roll
    }
    GROUP {
        string id
        string name
        array members
        array snappmaps
        array admins
        string creator
    }
```