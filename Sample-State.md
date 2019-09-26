# Sample State

```
{
  entities: {
    boards: {
      1: {
        id: 1,
        adminId: 2,
        title: 'Assist the Cook',
        activeState: true
      }
    },
    lists: {
      1: {
        id: 1,
        boardId: 1,
        position: 1
        title: 'Todo',
      },
      2: {
        id: 2,
        boardId: 1,
        position: 2
        title: 'Doing',
      },
      3: {
        id: 2,
        boardId: 1,
        position: 3
        title: 'Done',
      },
    },
    cards: {
      1: {
        id: 1,
        listId: 1,
        position: 1
        title: 'Obtain flour',
      },
      2: {
        id: 2,
        listId: 2,
        position: 1
        title: 'Obtain egg',
      },
    }
    comments: {
      1: {
        id: 1,
        authorId: 3,
        cardId: 1,
        body: 'There's a flour mill north of Lumbridge.'
      },
      2: {
        id: 2,
        authorId: 5,
        cardId: 1,
        body: 'Don't forget to bring an empty pot!'
      }
    }
    labels: {
      1: {
        id: 1,
        cardId: 1,
        name: 'Beginner Quest'
      }
    }
  },
  users: {
    2: {
      id: 2,
      email: 'newPlayer2007@example.com',
      boardsIds: [1],
      commentIds: []
    },
    5: {
      id: 2,
      email: 'progamer@example.com',
      boardsIds: [1],
      commentIds: [2]
    }
  }
  ui: {
    loading: true/false,
  },
  errors: {
    login: ['Invalid username or password'],
    signUpForm: [
      'Password must be at least 8 characters',
      'Email is already associated with an account',
      'Email cannot be blank'
      ],
    boardForm: ['Title cannot be blank'],
    board: ['You do not have access to this board'],
    listForm: ['Title cannot be blank'],
    cardForm: ['Title cannot be blank'],
    commentForm: ['Comment cannot be blank'],
    labelForm: ['Name cannot be blank']
  },
  session: {
    currentUserId: 5
  }
}
```