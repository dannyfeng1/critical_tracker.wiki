# Sample State
```
import "./styles.css";

document.getElementById("app").innerHTML = `
<h1>Hello Vanilla!</h1>
<div>
  We use the same configuration as Parcel to bundle this sandbox, you can find more
  info about Parcel 
  <a href="https://parceljs.org" target="_blank" rel="noopener noreferrer">here</a>.
</div>
`;
{
  entities: {
    projects: {
      1: {
        id: 1,
        title: 'Seasonal Entertainment Tracker',
        description: 'tracks seasonal tv shows',
        projectOwnerId: 23,
        velocity: 10,
        velocityStrategy: 9,
        members: [23, 42, 188, 322, 555]
      }
      2: {
        id: 2,
        title: 'PhotoBook App',
        description: 'creates scrapbooks from user input',
        projectOwnerId: 12,
        velocity: 10,
        velocityStrategy: 12,
        members: [37, 52, 167, 222, 465]
      }
    }
    users: {
      1: {
        id: 1,
        username: 'Prometheus'
        email: 'grantedfire@greece.org',
        name: 'Prometheus Flame',
        projectsOwned: [3, 7],
        storiesOwned: [2, 18, 55, 71],
        storiesFollowed: [2, 12, 18, 55, 64, 71, 88]
      }
      2: {
        id: 2,
        username: 'Atlas'
        email: 'heavylifter@greece.org',
        name: 'Atlas Globe',
        projectsOwned: [],
        storiesOwned: [5, 16, 45, 51],
        storiesFollowed: [2, 5, 13, 16, 18, 45, 51, 62, 81, 98]
      }
    }
    stories: {
      1: {
        id: 1,
        title: 'Set up routes for user authentication',
        description: 'rails routers',
        points: 1,
        storyState: 'started',
        storyType: 'Feature'
        storyOwnerId: 23,
        projectId: 5
      }
      2: {
        id: 2,
        title: 'Create frontend components for authentication',
        description: 'react component conditionally rendered on signed in status',
        points: 2,
        storyState: 'unstarted',
        storyType: 'Feature'
        storyOwnerId: 43,
        projectId: 16
      }
    }
  },
  session: {
    currentUser: 43
  },
  ui: {
      loadingIcon: {
        loginLoad: true,
        projectCreation: true,
        storyCreation: true,
        searchQuery: true
      }
  },
  errors: {
      signIn: ['Username already taken', 'Password insecure'],
      logIn: ['Incorrect username/password'],
      sessionErrors: ['Session has expired'],
      projectForm: ['Name cannot be blank'],
      storyForm: ['Name cannot be blank'],
      searchQuery: ['No results found']
  }
}
```