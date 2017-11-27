# table name
### user
### chatroom
### match
### category
### restaurant
### foodmenu
### checkyet
  
# attribute  
### user
* email varchar(50) primary key
* pw varchar(20) not null
* nick varchar(10) not null
* score float(2,1)
* recommend (보류)
  
### chatroom
* user_id not null
* match_id not null
* content (보류)
  
### match
* id int auto_increment primary key
* timeslot 
* max_people
* create_time
* create_user
* memo
* category_id

### category
* id
* food_category
* restaurant_id

### restaurant
* id
* location
* name
* business_hour
* score

### foodmenu
* restaurant_id
* menu
* cost

### checkyet
* id
* user_id
* create_time
* recommend
* restaurant_name
* food_category
* location
* menu
* cost
* business_hour