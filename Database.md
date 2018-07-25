* [Specification](#specification)
  * [Class diagram](#class-diagram)
  * [Tables](#Tables)
    * [seat_map](#table-seat-map)
    * [users](#table-users)
    * [user_group](#table-user-group)
  * [Constraints](#constraints)
    * [users](#constraints-users)
# <a name="specification">Specification</a>
## <a name="class-diagram">Class diagram</a>
![alt text](https://i.imgur.com/2mx0vFS.png "Cybo")
## <a name="tables">Tables</a>
### <a name="table-seat-map">seat_map</a>

>CREATE TABLE `seat_map` (
  `id` int(11)PRIMARY KEY AUTO_INCREMENT NOT NULL,
  `name` varchar(100) COLLATE utf32_vietnamese_ci DEFAULT NULL,
  `users_seat` blob NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf32 COLLATE=utf32_vietnamese_ci;

#### Description
- This table stores values of seat maps. Each seat map includes:
    - `id`: id value, this value is auto increment so that you don't need to input it when you want to insert a new row.
    - `name`: name of that seat map.
    - `users_seat`: a JSON stores the position of users on that seat map. Example:
  
  ``` 
  {   
       "users_seat": {
                "user1": {  
                    "ID" : "3",  
                    "X" : "456",  
                    "Y" : " 789"  },
                "user2": {  
                    "ID" : "9",  
                    "X" : "426",  
                    "Y" : " 489"  }
        }
    }

### <a name="table-users">users</a>

>CREATE TABLE `users` (  
  `id` int(11) PRIMARY KEY AUTO_INCREMENT NOT NULL,  
  `name` varchar(100) COLLATE utf32_vietnamese_ci DEFAULT NULL,  
  `password` varchar(255) COLLATE utf32_vietnamese_ci NOT NULL,  
  `group_id` int(11) DEFAULT '1',  
  `email` varchar(100) UNIQUE KEY COLLATE utf32_vietnamese_ci DEFAULT NULL,  
  `permission` int(11) NOT NULL DEFAULT '0',  
  `username` varchar(100) UNIQUE KEY COLLATE utf32_vietnamese_ci NOT NULL,  
  `short_name` varchar(100) COLLATE utf32_vietnamese_ci NOT NULL  
)  ENGINE=InnoDB DEFAULT CHARSET=utf32 COLLATE=utf32_vietnamese_ci;


#### Description
- This table stores the values of users. Each user includes:
    - `id`: id value, this value is auto increment so that you don't need to input it when you want to insert a new row.
    - `name`: name of that user.
    - `password`: password which had been encoded.
    - `group_id`: id of the group which that user is in.
    - `email`: email user.
    - `permission`: permission for that user. there are 2 levels: 0 and 1. The default value is 0, which only can view and can't edit or delete anything (normal user). Value 1 is only for the admin user, who can add, edit or delete users, seat maps, groups.


### <a name="table-user-group">user_group</a>

>CREATE TABLE `user_group` (  
  `name` varchar(100) UNIQUE KEY COLLATE utf32_vietnamese_ci NOT NULL,  
  `id` int(11) PRIMARY KEY AUTO_INCREMENT NOT NULL  
) ENGINE=InnoDB DEFAULT CHARSET=utf32 COLLATE=utf32_vietnamese_ci;
#### Description
- This table stores values of groups. Each group includes:
    - `id`: id value, this value is auto increment so that you don't need to input it when you want to insert a new row.
    - `name`: name of the group.


## <a name="constraints">Constraints</a>

### <a name="constraints-users">users</a>
>ALTER TABLE `users`
  ADD CONSTRAINT `users_group_id` FOREIGN KEY (`group_id`) REFERENCES `user_group` (`id`);
 #### Description

