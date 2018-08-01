* [Specification](#specification)
  * [Class diagram](#class-diagram)
  * [Tables](#Tables)
    * [seat_maps](#table-seat-maps)
    * [users](#table-users)
    * [user_groups](#table-user-groups)
    * [user_seats](#table-user-seats)
    
# <a name="specification">Specification</a>
## <a name="class-diagram">Class diagram</a>
![alt text](https://i.imgur.com/gcKjfVj.png "Cybo")
## <a name="tables">Tables</a>
### <a name="table-seat-maps">seat_maps</a>

```
CREATE TABLE `seat_maps` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `name` varchar(255) COLLATE utf32_vietnamese_ci DEFAULT NULL,
  `img` varchar(5) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf32 COLLATE=utf32_vietnamese_ci;
```

#### Description
- This table stores values of seat maps. Each seat map includes:
    - `id`: int(10), id value, this value is auto increment so that you don't need to input it when you want to insert a new row.
    - `name`: varchar(100), name of that seat map.
    - `img`: (varchar5), extension of seat map image file including prefix dot.


### <a name="table-user-groups">user_groups</a>

```
CREATE TABLE `user_groups` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `name` varchar(100) NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `user_groups_name_unique` (`name`)
) ENGINE=InnoDB DEFAULT CHARSET=utf32 COLLATE=utf32_vietnamese_ci;
```

#### Description
- This table stores the values of groups. Each group includes:
    - `id`: int(10), id value, this value is auto increment so that you don't need to input it when you want to insert a new row.
    - `name`: varchar(100), the name of the group.


### <a name="table-users">users</a>

```
CREATE TABLE `users` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `name` varchar(100) DEFAULT NULL,
  `password` varchar(255) NOT NULL,
  `user_group_id` int(10) unsigned DEFAULT '1',
  `email` varchar(100) DEFAULT NULL,
  `permission` tinyint(4) NOT NULL DEFAULT '0',
  `username` varchar(100) NOT NULL,
  `short_name` varchar(100) NOT NULL,
  `phone` varchar(15) DEFAULT NULL,
  `img` varchar(5) DEFAULT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `users_username_unique` (`username`),
  UNIQUE KEY `users_email_unique` (`email`),
  KEY `users_user_group_id_foreign` (`user_group_id`),
  CONSTRAINT `users_user_group_id_foreign` FOREIGN KEY (`user_group_id`) REFERENCES `user_groups` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf32 COLLATE=utf32_vietnamese_ci;
```

#### Description
- This table stores the values of users. Each user includes:
    - `id`: int(10), id value, this value is auto increment so that you don't need to input it when you want to insert a new row.
    - `name`: varchar(100), the name of that user.
    - `password`: varchar(255), the password which had been encoded.
    - `user_group_id`: int(10), the id of the group which that user is in.
    - `email`: varchar(100), email user.
    - `permission`: tinyint(4), permission for that user. there are 2 levels: 0 and 1. The default value is 0, which only can view and can't edit or delete anything (normal user). Value 1 is only for the admin user, who can add, edit or delete users, seat maps, groups.
    - `username` varchar(100) name using for login.
    - `short_name` varchar(100) name using for display in small area
    - `phone` varchar(15) phone number of user.
    - `img` varchar(5) extension of user avatar image file including prefix dot.


### <a name="table-user-seats">user_seats</a>

```
CREATE TABLE `user_seats` (
  `user_id` int(10) unsigned NOT NULL,
  `seat_map_id` int(10) unsigned NOT NULL,
  `x` smallint(6) NOT NULL,
  `y` smallint(6) NOT NULL,
  KEY `user_seats_user_id_foreign` (`user_id`),
  KEY `user_seats_seat_map_id_foreign` (`seat_map_id`),
  CONSTRAINT `user_seats_seat_map_id_foreign` FOREIGN KEY (`seat_map_id`) REFERENCES `seat_maps` (`id`) ON DELETE CASCADE,
  CONSTRAINT `user_seats_user_id_foreign` FOREIGN KEY (`user_id`) REFERENCES `users` (`id`) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf32 COLLATE=utf32_vietnamese_ci;
ALTER TABLE `user_seat`
  ADD PRIMARY KEY (`user_id`,`seat_map_id`);
```

#### Description
- This table stores the values of the user positions on each seat map. Each row includes:
    - `user_id`: int(10), the id of the user.
    - `seat_map_id` : int(10), id of the seat map.
    - `x`: smallint(6), the X coordinate of that user's position on that seat map (1 ~ 0.01%).
    - `y`: smallint(6), the Y coordinate of that user's position on that seat map (1 ~ 0.01%).
- When you delete a user or a seat map, all of its user_seat will be deleted too.
