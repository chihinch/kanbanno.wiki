# Schema

## Table of Contents
* [users](#users)
* [boards](#boards)
* [board_memberships](#board_memberships-joins-table)
* [lists](#lists)
* [cards](#cards)
* [comments](#comments)
* [due_dates](#due_dates)
* [labels](#labels)

***

## users
| Column Name     | Data Type | Details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| name            | string    | not null, indexed, unique |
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
| title        | string    | not null                       |
| description  | text      | optional                       |
| admin_id     | integer   | not null, indexed, foreign key |
| archived     | boolean   | not null                       |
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
| prev_list_id| integer   | optional                       |
| next_list_id| integer   | optional                       |
| archived    | boolean   | not null              |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* A list belongs to a board
* A list has many cards
* A list tracks its position within a board through prev/next_list_id

## cards
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| title       | string    | not null                       |
| description | text      | optional
| list_id     | integer   | not null, indexed, foreign key |
| prev_card_id| integer   | optional                       |
| next_card_id| integer   | optional                       |
| due_date    | datetime  | optional                       |
| archived    | boolean   | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* A card belongs to a list
* A card has many comments
* A card has one due date
* A card has many labels 
* A card tracks its position within a list through prev/next_list_id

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

## labels
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| name        | string    | not null                       |
| card_id     | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* A belongs to a card