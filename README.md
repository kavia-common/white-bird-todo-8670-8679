# White Bird Todo App

## Overview

White Bird is a simple, lightweight todo application that allows users to manage daily tasks efficiently. The app provides an intuitive interface to add, edit, and delete tasks without any authentication or advanced features, focusing on speed and ease of use.

The project is built using modern React (with vanilla CSS) for the frontend, ensuring fast loading times, clean design, and minimal dependencies. It is intended as a starter template or a basis for further extensions rather than a fully-featured production solution.

## Features

- Add, edit, and delete todo tasks
- Responsive UI that adapts to desktop and mobile screens
- Theme toggle (light/dark mode)
- No authentication required
- Simple, fast, and minimal; suitable for demos and prototypes
- Customizable styles via CSS variables (`src/App.css`)

## Getting Started

These instructions will help you run the White Bird todo app locally for development and testing purposes.

### Prerequisites

- [Node.js](https://nodejs.org/en/) (v16 or later recommended)
- [npm](https://www.npmjs.com/) (usually ships with Node.js)

### Installation

1. **Clone the repository:**
   ```sh
   git clone <repo-url>
   cd white-bird-todo-8670-8679/white_bird_frontend
   ```

2. **Install dependencies:**
   ```sh
   npm install
   ```

### Running the App in Development

To start the development server, run:

```sh
npm start
```

The app will be accessible by default at [http://localhost:3000](http://localhost:3000).

### Running Tests

To run unit tests:

```sh
npm test
```

### Building for Production

To create an optimized production build:

```sh
npm run build
```

Build artifacts are generated in the `build/` directory.

## Environment Variables

White Bird uses the following environment variables, which can be set in a `.env` file at the project root (`white_bird_frontend`):

| Variable Name                    | Description                                                       |
|----------------------------------|-------------------------------------------------------------------|
| REACT_APP_API_BASE               | Base URL for backend API requests                                 |
| REACT_APP_BACKEND_URL            | URL for the backend service                                       |
| REACT_APP_FRONTEND_URL           | The URL where the frontend is deployed                            |
| REACT_APP_WS_URL                 | WebSocket endpoint URL (if used)                                  |
| REACT_APP_NODE_ENV               | Node environment (`development`, `production`, etc.)              |
| REACT_APP_NEXT_TELEMETRY_DISABLED| Disable Next.js telemetry (if used)                               |
| REACT_APP_ENABLE_SOURCE_MAPS     | Enable or disable source maps (`true`/`false`)                    |
| REACT_APP_PORT                   | Port on which the frontend server runs                            |
| REACT_APP_TRUST_PROXY            | Enable trust proxy headers (`true`/`false`)                       |
| REACT_APP_LOG_LEVEL              | Log level for application output (`info`, `debug`, etc.)          |
| REACT_APP_HEALTHCHECK_PATH       | Path for healthcheck endpoint                                     |
| REACT_APP_FEATURE_FLAGS          | Feature flag configuration                                        |
| REACT_APP_EXPERIMENTS_ENABLED    | Enable or disable experiments (`true`/`false`)                    |

Most variables are optional for default development. For local testing, at minimum, `REACT_APP_API_BASE` or a correctly configured backend endpoint may be needed.

## Usage

Open the app in your web browser. The main screen allows you to:

- **Add a task:** Enter text in the input field and press Enter or click "Add".
- **Edit a task:** (If implemented) Use the edit button/icon on a todo item to modify its text.
- **Delete a task:** Click the delete button/icon next to a task to remove it.
- **Toggle theme:** Click the theme button in the top-right to switch between light and dark modes.

No login or registration is required.

## Customization

- To change brand colors or UI appearance, modify the CSS variables in `src/App.css`.
- Add your own components in the `src/` directory following the existing style.
- For more about React or customizing the template, see the [React documentation](https://reactjs.org/).

## Project Structure

```
white-bird-todo-8670-8679/
└── white_bird_frontend/
    ├── public/
    ├── src/
    │   ├── App.js
    │   ├── App.css
    │   └── ...
    ├── package.json
    └── README.md
```

## License

This template is provided for educational and demonstration use. See LICENSE file for more details if available.

---

**For any issues or contributions, please open a pull request or issue in the repo.**

