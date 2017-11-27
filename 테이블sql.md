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
* pw varchar(20)
* nick varchar(10)
* score float(2,1)
* 추천인수
  
### chatroom
* user_id
* match_id
* content
  
### match
* id
* 