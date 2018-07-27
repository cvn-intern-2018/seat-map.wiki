* [Specification](#specification)
  * [Class diagram](#class-diagram)
  * [Tables](#Tables)
    * [seat_map](#table-seat-map)
    * [users](#table-users)
    * [user_group](#table-user-group)
    * [user_seat](#table-user-seat)
  * [Constraints](#constraints)
    * [users](#constraints-users)
    * [user_seat](#constraints-user-seat)
# <a name="specification">Specification</a>
## <a name="class-diagram">Class diagram</a>
![alt text](https://i.imgur.com/gcKjfVj.png "Cybo")
## <a name="tables">Tables</a>
### <a name="table-seat-map">seat_map</a>

```
CREATE TABLE `seat_map` (
  `id` int(11) NOT NULL,
  `name` varchar(100) COLLATE utf32_vietnamese_ci DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf32 COLLATE=utf32_vietnamese_ci;
```

#### Description
- This table stores values of seat maps. Each seat map includes:
    - `id`: int(11), id value, this value is auto increment so that you don't need to input it when you want to insert a new row.
    - `name`: varchar(100), name of that seat map.
### <a name="table-users">users</a>

```
CREATE TABLE `users` (
  `id` int(11) NOT NULL,
  `name` varchar(100) COLLATE utf32_vietnamese_ci DEFAULT NULL,
  `password` varchar(255) COLLATE utf32_vietnamese_ci NOT NULL,
  `user_group_id` int(11) DEFAULT '1',
  `email` varchar(100) COLLATE utf32_vietnamese_ci DEFAULT NULL,
  `permission` tinyint(4) NOT NULL DEFAULT '0',
  `username` varchar(100) COLLATE utf32_vietnamese_ci NOT NULL,
  `short_name` varchar(100) COLLATE utf32_vietnamese_ci NOT NULL,
  `phone` varchar(15) COLLATE utf32_vietnamese_ci NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf32 COLLATE=utf32_vietnamese_ci;
```

#### Description
- This table stores the values of users. Each user includes:
    - `id`: int(11), id value, this value is auto increment so that you don't need to input it when you want to insert a new row.
    - `name`: varchar(100), the name of that user.
    - `password`: varchar(255), the password which had been encoded.
    - `group_id`: int(11), the id of the group which that user is in.
    - `email`: varchar(100), email user.
    - `permission`: tinyint(4), permission for that user. there are 2 levels: 0 and 1. The default value is 0, which only can view and can't edit or delete anything (normal user). Value 1 is only for the admin user, who can add, edit or delete users, seat maps, groups.


### <a name="table-user-group">user_group</a>

```
CREATE TABLE `user_group` (  
  `name` varchar(100) UNIQUE KEY COLLATE utf32_vietnamese_ci NOT NULL,  
  `id` int(11) PRIMARY KEY AUTO_INCREMENT NOT NULL  
) ENGINE=InnoDB DEFAULT CHARSET=utf32 COLLATE=utf32_vietnamese_ci;
```

#### Description
- This table stores the values of groups. Each group includes:
    - `id`: int(11), id value, this value is auto increment so that you don't need to input it when you want to insert a new row.
    - `name`: varchar(100), the name of the group.

### <a name="table-user-seat">user_seat</a>

```
CREATE TABLE `user_seat` (
  `seat_map_id` int(11) NOT NULL,
  `user_id` int(11) NOT NULL,
  `X` smallint(6) NOT NULL,
  `Y` smallint(6) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf32 COLLATE=utf32_vietnamese_ci;
ALTER TABLE `user_seat`
  ADD PRIMARY KEY (`user_id`,`seat_map_id`);
```

#### Description
- This table stores the values of the user positions on each seat map. Each row includes:
    - `user_id`: int(11), the id of the user.
    - `seat_map_id` : int(11), id of the seat map.
    - `X`: smallint(6), the X coordinate of that user's position on that seat map.
    - `Y`: smallint(6), the Y coordinate of that user's position on that seat map.
    


## <a name="constraints">Constraints</a>

### <a name="constraints-users">users</a>
```
ALTER TABLE `users`
  ADD CONSTRAINT `users_group_id` FOREIGN KEY (`group_id`) REFERENCES `user_group` (`id`);
```
 #### Description
none
 ### <a name="constraints-user_seat">user_seat</a>
 ```
ALTER TABLE `user_seat`
  ADD CONSTRAINT `seat_map_id` FOREIGN KEY (`seat_map_id`) REFERENCES `seat_map` (`id`) ON DELETE CASCADE,
  ADD CONSTRAINT `user_id_users_id` FOREIGN KEY (`user_id`) REFERENCES `users` (`id`) ON DELETE CASCADE;
```
 #### Description
 When you delete a user or a seat map, all of its user_seat will be deleted too.