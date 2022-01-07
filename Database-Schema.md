# Users
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| email         | string(3,256) | not null, unique  | 
| username      | string(3,30)  | not null, unique  |
| hashedPassword | string       | not null  |
| createdAt	| timestamp     | not null  |
| updatedAt	| timestamp     | not null  |

# Images
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| userId        | integer       | not null  | 
| imageUrl      | string        | not null  |
| tags          | array         | not null, defaultValue = [] |
| favoritedCount| integer       | not null, defaultValue = 0 |
| createdAt	| timestamp     | not null  |
| updatedAt	| timestamp     | not null  |

* `userId` references `Users` table

# Favorites
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| userId        | integer       | not null  | 
| imageId       | integer       | not null  |
| createdAt	| timestamp     | not null  |
| updatedAt	| timestamp     | not null  |

* `userId` references `Users` table
* `imageId` references `Images` table

# Reviews
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| userId        | integer       | not null  | 
| artistId      | integer       | not null  |
| reviewText    | text          | not null  |
| rating        | integer(1,5)  | not null  |
| reviewImageUrl| string        |           |
| createdAt	| timestamp     | not null  |
| updatedAt	| timestamp     | not null  |

* `userId` references `Users` table
* `artistId` references `Users` table

# Profiles
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| userId        | integer       | not null  |
| fullName      | string        |           |
| profilePic    | string        | defaultValue = 'anon-image' |
| location      | string        | not null  |
| contact       | string        |           |
| description   | text          |           |
| specialties   | array         | not null, defaultValue = [] |
| createdAt	| timestamp     | not null  |
| updatedAt	| timestamp     | not null  |

* `userId` references `Users` table

# Roles
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| name          | string        | not null  | 
| createdAt	| timestamp     | not null  |
| updatedAt	| timestamp     | not null  |

# UserRoles
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| userId        | integer       | not null  | 
| roleId        | integer       | not null  |
| createdAt	| timestamp     | not null  |
| updatedAt	| timestamp     | not null  |

* `userId` references `Users` table
* `roleId` references `Roles` table