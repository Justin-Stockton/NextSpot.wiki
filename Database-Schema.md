
![image](https://user-images.githubusercontent.com/99220434/182409133-18f9d294-2840-4b03-8c7d-48465e415997.png)


# Three main tables and Users

## `Users`

| Column Name    | Data Type   | Details               |
| -------------- | ----------- | --------------------- |
| id             | integer     | not null, primary key |
| username       | string(20)  | not null, unique      |
| email          | string(100) | not null, unique      |
| hashedPassword | string(100) | not null              |
| createdAt      | timestamp   | not null              |
| updatedAt      | timestamp   | not null              |

## `Spots`

| Column Name    | Data Type   | Details               |
| -------------- | ----------- | --------------------- |
| id             | integer     | not null, primary key |
| ownerId        | integer     | not null, FK Users    |
| name           | string(50)  | not null              |
| price          | integer     | not null              |
| street address | string(600) | not null              |
| city           | string(50)  | not null              |
| state          | string(50)  | not null              |
| zip            | integer     | not null              |
| location       | string(50)  |                       |
| createdAt      | timestamp   | not null              |
| updatedAt      | timestamp   | not null              |

## `Bookings`

| Column Name | Data Type  | Details               |
| ----------- | ---------- | --------------------- |
| id          | integer    | not null, primary key |
| userId      | integer    | not null, FK Users    |
| spotId      | string(20) | not null, FK Spots    |
| startDate   | Date       | not null              |
| endDate     | Date       | not null              |
| createdAt   | timestamp  | not null              |
| updatedAt   | timestamp  | not null              |

## `Reviews`

| Column Name | Data Type    | Details               |
| ----------- | ------------ | --------------------- |
| id          | integer      | not null, primary key |
| userId      | integer      | not null, FK Users    |
| spotId      | integer      | not null, FK Spots    |
| title       | string(50)   | not null              |
| review      | string(2000) | not null              |
| createdAt   | timestamp    | not null              |
| updatedAt   | timestamp    | not null              |

## `Bonus Features`

## `Favorites`

| Column Name | Data Type | Details               |
| ----------- | --------- | --------------------- |
| id          | integer   | not null, primary key |
| spotId      | integer   | not null, FK Spots    |
| userId      | integer   | not null, FK Users    |
| createdAt   | timestamp | not null              |
| updatedAt   | timestamp | not null              |

## `WishLists`

| Column Name | Data Type  | Details               |
| ----------- | ---------- | --------------------- |
| id          | integer    | not null, primary key |
| spotId      | integer    | not null, FK spots    |
| userId      | string(20) | not null FK Users     |
| name        | string(50) | not null              |
| createdAt   | timestamp  | not null              |
| updatedAt   | timestamp  | not null              |