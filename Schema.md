### User
column name | data type | details
------------ | ------------- | -------------
id | integer | not null, primary key
username | string | not null, indexed
first_name | string | not null, indexed
last_name | string | not null, indexed
email | string | not null, indexed
password_digest | string | not null
session_token | string | not null, indexed, unique
created_at | datetime | not null
updated_at | datetime | not null
***
### Tracks
column name | data type | details
------------ | ------------- | -------------
id | integer | not null, primary key
title | string | not null, indexed
artist_id | integer | not null, indexed, foreign key on Artists
album_id | integer | not null, indexed, foreign key on Albums
created_at | datetime | not null
updated_at | datetime | not null
***
### Artists
column name | data type | details
------------ | ------------- | -------------
id | integer | not null, primary key
name | string | not null, indexed
created_at | datetime | not null
updated_at | datetime | not null
***
### Albums
column name | data type | details
------------ | ------------- | -------------
id | integer | not null, primary key
title | string | not null, indexed
artist_id | integer | not null, indexed, foreign key on Artists
created_at | datetime | not null
updated_at | datetime | not null
***
### Playlists
column name | data type | details
------------ | ------------- | -------------
id | integer | not null, primary key
title | string | not null, indexed
user_id | integer | not null, indexed, foreign key on Users
created_at | datetime | not null
updated_at | datetime | not null
***
### Playlist Tracks
column name | data type | details
------------ | ------------- | -------------
id | integer | not null, primary key
track_id | integer | not null, indexed, foreign key on Tracks
user_id | integer | not null, indexed, foreign key on Users
created_at | datetime | not null
updated_at | datetime | not null
***
### User Follows
column name | data type | details
------------ | ------------- | -------------
id | integer | not null, primary key
follower_id | integer | not null, indexed, self join on Users
followed_user_id | integer | not null, indexed, self join on Users
created_at | datetime | not null
updated_at | datetime | not null
***
### Artist Follows
column name | data type | details
------------ | ------------- | -------------
id | integer | not null, primary key
artist_id | integer | not null, indexed, foreign key on Artists
user_id | integer | not null, indexed, foreign key on Users
created_at | datetime | not null
updated_at | datetime | not null
***
### Playlist Follows
column name | data type | details
------------ | ------------- | -------------
id | integer | not null, primary key
playlist_id | integer | not null, indexed, foreign key on Playlists
user_id | integer | not null, indexed, foreign key on Users
created_at | datetime | not null
updated_at | datetime | not null
***
### Favorited Tracks
column name | data type | details
------------ | ------------- | -------------
id | integer | not null, primary key
user_id | integer | not null, indexed, foreign key on Users
track_id | integer | not null, indexed, foreign key on Tracks