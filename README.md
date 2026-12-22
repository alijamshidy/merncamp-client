# MERNCAMP client

The web frontend of MERNCAMP, a social network for developers. Members publish rich-text posts, follow other developers, and receive new posts in real time. The client is a Next.js app that talks to the [merncamp-server](https://github.com/alijamshidy/merncamp-server) API.

![Public home page with a grid of posts](docs/screenshots/feed.png)

## Features

- Registration, login, and password reset with a secret answer
- A public home page that lists every post and refreshes when someone publishes
- A dashboard with a rich-text post editor, image upload, and a paginated news feed of the people you follow
- Likes, comments, post editing, and post deletion
- People suggestions, user search, follow and unfollow, and public profile pages
- Profile editing for name, username, about text, password, and avatar
- An admin page that lists all posts and deletes any of them
- Route guards that redirect signed-out users to the login page and non-admins to the home page

![Dashboard with the post editor, news feed, and people to follow](docs/screenshots/dashboard.png)

## Tech stack

- [Next.js 15](https://nextjs.org/) with the Pages Router, and [React 18](https://react.dev/)
- [Tailwind CSS 4](https://tailwindcss.com/) and [Ant Design 5](https://ant.design/)
- [React Quill](https://github.com/zenoamaro/react-quill) for the rich-text editor, rendered with `html-react-parser`
- [Axios](https://axios-http.com/) for HTTP and [Socket.IO client](https://socket.io/) for live updates
- [React Toastify](https://fkhadra.github.io/react-toastify/) for notifications and [Moment](https://momentjs.com/) for dates

## Getting started

Start the API first. Follow the setup in [merncamp-server](https://github.com/alijamshidy/merncamp-server#getting-started) and keep it running on port 8000.

```bash
git clone https://github.com/alijamshidy/merncamp-client.git
cd merncamp-client
npm install
cp .env.example .env.local
npm run dev
```

Open `http://localhost:3000`. The server must set `CLIENT_URL=http://localhost:3000` so that CORS and Socket.IO accept this origin.

### Environment variables

| Variable | Description | Example |
| --- | --- | --- |
| `NEXT_PUBLIC_API` | Base URL of the REST API, including `/api` | `http://localhost:8000/api` |
| `NEXT_PUBLIC_SOCKETIO` | Base URL of the Socket.IO server | `http://localhost:8000` |

### Scripts

| Script | Description |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build |
| `npm start` | Run the production build |
| `npm run lint` | Run ESLint |
| `npm run lint:fix` | Fix lint problems automatically |

## How it works

`context/index.js` stores the signed-in user and JWT in React context and in `localStorage` under the key `auth`. It sets the Axios base URL from `NEXT_PUBLIC_API` and adds the `Authorization: Bearer` header to every request.

`UserRoute` and `AdminRoute` wrap protected pages. They call `/current-user` or `/current-admin` and redirect when the API rejects the token.

The home page and the dashboard connect to Socket.IO. After a user publishes a post, the dashboard emits `new-post`, and the server broadcasts it to every other open home page.

## Pages

| Route | Access | Description |
| --- | --- | --- |
| `/` | Public | All posts with live updates |
| `/register`, `/login`, `/forgot-password` | Public | Account access |
| `/post/view/[_id]` and `/post/[_id]` | Public | Post details |
| `/user/[username]` | Public | Public profile |
| `/user/dashboard` | Signed in | Post editor, news feed, and people to follow |
| `/user/following` | Signed in | Users you follow |
| `/user/profile/update` | Signed in | Edit your profile |
| `/user/post/[_id]` | Signed in | Edit one of your posts |
| `/admin` | Admin | Moderate all posts |

![Registration page](docs/screenshots/register.png)

## Project structure

```text
pages/        routes for the Next.js Pages Router
components/   cards, forms, route guards, navigation, and search
context/      user and token state
functions/    shared helpers
public/       static assets and images
```

> [!WARNING]
> `getServerSideProps` in `pages/index.jsx` requests the hardcoded URL `http://localhost:8000/api/posts`, and `NEXT_PUBLIC_API` has no effect there. Replace that URL when you deploy the API elsewhere.
