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
![alt text](https://i.imgur.com/vgeHsgp.png "Cybo")
## <a name="tables">Tables</a>
### <a name="table-seat-map">seat_map</a>

>CREATE TABLE `seat_map` (  
  `id` int(11) PRIMARY KEY NOT NULL AUTO_INCREMENT,  
  `name` varchar(100) COLLATE utf32_vietnamese_ci DEFAULT NULL  
) ENGINE=InnoDB DEFAULT CHARSET=utf32 COLLATE=utf32_vietnamese_ci;
#### Description


### <a name="table-users">users</a>

>CREATE TABLE `users` (  
  `id` int(11) PRIMARY KEY AUTO_INCREMENT NOT NULL,  
  `name` varchar(100) COLLATE utf32_vietnamese_ci DEFAULT NULL,  
  `password` varchar(255) COLLATE utf32_vietnamese_ci NOT NULL,  
  `group_id` int(11) DEFAULT '1',  
  `email` varchar(100) COLLATE utf32_vietnamese_ci DEFAULT NULL,  
  `permission` int(11) NOT NULL DEFAULT '0',  
  `username` varchar(100) COLLATE utf32_vietnamese_ci NOT NULL,  
  `short_name` varchar(100) COLLATE utf32_vietnamese_ci NOT NULL  
)  ENGINE=InnoDB DEFAULT CHARSET=utf32 COLLATE=utf32_vietnamese_ci;


#### Description



### <a name="table-user-group">user_group</a>

>CREATE TABLE `user_group` (  
  `name` varchar(100) COLLATE utf32_vietnamese_ci NOT NULL,  
  `id` int(11) PRIMARY KEY AUTO_INCREMENT NOT NULL  
) ENGINE=InnoDB DEFAULT CHARSET=utf32 COLLATE=utf32_vietnamese_ci;
#### Description

### <a name="table-user-seat">user_seat</a>

>CREATE TABLE `user_seat` (  
  `user_id` int(11) DEFAULT NULL,  
  `seat_map_id` int(11) DEFAULT NULL,  
  `x` float DEFAULT NULL,  
  `y` float DEFAULT NULL  
) ENGINE=InnoDB DEFAULT CHARSET=utf32 COLLATE=utf32_vietnamese_ci;

#### Description

## <a name="constraints">Constraints</a>

### <a name="constraints-users">users</a>
>ALTER TABLE `users`
  ADD CONSTRAINT `users_group_id` FOREIGN KEY (`group_id`) REFERENCES `user_group` (`id`);
 #### Description
### <a name="constraints-user-seat">user_seat</a>

>ALTER TABLE `user_seat`  
  ADD CONSTRAINT `user_seat_seat_map` FOREIGN KEY (`seat_map_id`) REFERENCES `seat_map` (`id`),  
  ADD CONSTRAINT `user_seat_user_id` FOREIGN KEY (`user_id`) REFERENCES `users` (`id`);
#### Description

