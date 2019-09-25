# Schema

## Table of Contents
* [users][https://github.com/chihinch/kanbanno/wiki/Schema/#users]
* [boards](https://github.com/chihinch/kanbanno/wiki/Schema/#boards)
* [board_memberships](https://github.com/chihinch/kanbanno/wiki/Schema/#board_memberships)
* [lists](https://github.com/chihinch/kanbanno/wiki/Schema/#lists)
* [cards](https://github.com/chihinch/kanbanno/wiki/Schema/#cards)
* [comments](https://github.com/chihinch/kanbanno/wiki/Schema/#comments)
* [due_dates](https://github.com/chihinch/kanbanno/wiki/Schema/#due_dates)
* [labels](https://github.com/chihinch/kanbanno/wiki/Schema/#labels)

***

## users
| Column Name     | Data Type | Details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | text      | not null                  |
| session_token   | text      | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* Users have many boards
* Users have many comments

## boards
| Column Name  | Data Type | Details                        |
|--------------|-----------|--------------------------------|
| id           | integer   | not null, primary key          |
| admin_id     | integer   | not null, indexed, foreign key |
| active_state | boolean   | not null                       |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |

* Boards belong to an admin
* Boards have many members
* Boards have many lists

## board_memberships (joins table)
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| board_id    | integer   | not null, indexed, foreign key |
| member_id   | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

## lists
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| title       | string    | not null                       |
| board_id    | integer   | not null, indexed, foreign key |
| position    | integer   | not null, unique               |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* A list belongs to a board
* A list has many cards

## cards
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| title       | string    | not null                       |
| list_id     | integer   | not null, indexed, foreign key |
| position    | integer   | not null, unique               |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* A card belongs to a list
* A card has many comments
* A card has one due date
* A card has many labels

## comments
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| body        | text      | not null                       |
| author_id   | integer   | not null, indexed, foreign key |
| card_id     | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* A comment belongs to an author
* A comment belongs to a card

## due_dates
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| due_date    | datetime  | not null                       |
| card_id     | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* A due date belongs to a card

## labels
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| name        | string    | not null                       |
| card_id     | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* A belongs to a card