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
![alt text](https://i.imgur.com/YAfp5Uq.png "Cybo")
## <a name="tables">Tables</a>
### <a name="table-seat-map">seat_map</a>

>CREATE TABLE `seat_map` (
  `id` int(11)PRIMARY KEY AUTO_INCREMENT NOT NULL,
  `name` varchar(100) COLLATE utf32_vietnamese_ci DEFAULT NULL,
  `users_seat` blob NOT NULL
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


## <a name="constraints">Constraints</a>

### <a name="constraints-users">users</a>
>ALTER TABLE `users`
  ADD CONSTRAINT `users_group_id` FOREIGN KEY (`group_id`) REFERENCES `user_group` (`id`);
 #### Description

