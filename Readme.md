# graphql-boilerplate

#### How to install?

`git clone https://github.com/furkancelik/graphql-boilerplate.git`

`yarn install` or `npm install`

Copy `.env.example` to `.env` and fill in `DB_URI`, `PORT` and `SECRET_KEY`.

`yarn start`

Open Playground

`http://localhost:5000/graphql`

### File Structure

![](https://raw.githubusercontent.com/furkancelik/graphql-boilerplate/master/public/file_structure.jpg)

### How to run?

Open Playground

`http://localhost:5000/graphql`

---

#### User List (Query);

**Query**

```
{
  users {
    id
    username

  }
}

```

**Result**

```
{
  "data": {
    "users": [
      {
        "id": "5c7b4721ed6efe01d482054a",
        "username": "furkan"
      },
      {
        "id": "5c7c0958e95c100715f1dfef",
        ...
      },
      ...
    ]
  }
}
```

---

#### Post List (Query);

**Query**

```
{
  posts {
    id
    title
    user {
      username
    }
  }
}
```

**Result**

```
{
  "data": {
    "posts": [
      {
        "id": "5c7b49c14cc91002a15a0336",
        "title": "makale 1",
        "user": {
          "id": "5c7b4721ed6efe01d482054a",
          "username": "furkan"
        }
      },
      {
        "id": "5c7b4a0fb6022d02d49b46d8",
        "title": "makale 2",
        "user": {
          ...
        }
      },
      ...
    ]
  }
}
```

---

#### Register (Mutation)

**Query**

```
mutation($data: createUserInput!) {
  register(data: $data) {
    token
  }
}
```

**Variables**

```
{"data": {"fullName": "furkan çelik","username": "furkancelik","password": "123"}}
```

**Result**

```
{
  "data": {
    "register": {
      "token": "<JWT>"
    }
  }
}
```

---

#### Login (Mutation)

**Query**

```
mutation($data: loginUserInput) {
  login(data: $data) {
    token
  }
}
```

**Variables**

```
{"data": {"username": "furkan","password": "123"}}
```

**Result**

```
{
  "data": {
    "login": {
      "token": "<JWT>"
    }
  }
}
```

---

#### Create Post (Mutation / Authorized )

**Query**

```
mutation($data: createPostInput!) {
  createPost(data: $data) {
    id
    title
    user {
      username
    }
  }
}
```

**Variables**

```
{"data": {
  "title": "Makale Başlık",
  "desciption": "makale açıklama"
}}
```

**HTTP HEADERS**

```
{"Authorization":"<JWT from register or login>"}
```

**Result**

```
{
  "data": {
    "createPost": {
      "id": "5c7c902745ff651580efd2ea",
      "title": "Makale Başlık",
      "user": {
        "username": "furkan"
      }
    }
  }
}
```

---

## Architecture family

From 2018 to 2020 I built websites on a GraphQL API + React admin panel architecture and kept reworking it. These repositories are the versions that ended up on GitHub:

| Year | Repository | Role | Key technology |
| --- | --- | --- | --- |
| 2018 | [cms](https://github.com/furkancelik/cms) | Admin panel (CMS start) | React 16, MobX 4, AdminLTE 2 |
| 2019 | [graphql-boilerplate](https://github.com/furkancelik/graphql-boilerplate) | API boilerplate | Apollo Server (Express), Mongoose, bcrypt, JWT |
| 2019 | [react-admin-v0.1](https://github.com/furkancelik/react-admin-v0.1) | Admin panel | AdminLTE 3, Apollo Client hooks, JWT login |
| 2020 | [graphql-dataloader](https://github.com/furkancelik/graphql-dataloader) | Experiment | MongoDB driver, DataLoader, N+1 query logging |
| 2020 | [gql-api](https://github.com/furkancelik/gql-api) | API | PostgreSQL, DataLoader, JWT, schema merging |
| 2020 | [graphql-api-mongodb](https://github.com/furkancelik/graphql-api-mongodb) | API | Mongoose, DataLoader, JWT, file uploads |
| 2020 | [react-admin](https://github.com/furkancelik/react-admin) | Admin panel | Apollo Client, React Bootstrap, file manager |

This boilerplate is the 2019 base of the family: `graphql-dataloader` reuses its skeleton, the API side continues in `gql-api` and `graphql-api-mongodb`, and `react-admin` is the admin panel for the latter.
