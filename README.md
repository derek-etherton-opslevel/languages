# Vue.js Calendar

A beautiful, responsive calendar UI built with Vue.js 3.

## Features

- 📅 **Interactive Calendar** - Navigate through months and select dates
- 🎨 **Modern Design** - Beautiful gradient UI with smooth animations
- 📱 **Responsive** - Works on all screen sizes
- ⚡ **Fast** - Built with Vite for optimal performance
- 🗓️ **English Interface** - Clean, simple interface in English

## Installation

1. Install dependencies:

```bash
npm install
```

## Running the Application

Start the development server:

```bash
npm run dev
```

The application will be available at `http://localhost:5173`

## Building for Production

To create a production build:

```bash
npm run build
```

To preview the production build:

```bash
npm run preview
```

## Project Structure

```
languages/
├── index.html              # Main HTML file
├── package.json            # Dependencies and scripts
├── vite.config.js          # Vite configuration
├── src/
│   ├── main.js            # Application entry point
│   ├── App.vue            # Root component
│   └── components/
│       └── Calendar.vue   # Calendar component
└── README.md
```

## Features Details

### Calendar Component

- Navigate between months using arrow buttons
- Click on any date to select it
- "Today" button to quickly return to current date
- Visual indicators for:
  - Current day (purple gradient)
  - Selected day (darker purple)
  - Days from previous/next months (gray)
- Displays full month names (January, February, etc.)
- Shows abbreviated weekday names (Sun, Mon, Tue, etc.)

## Technologies Used

- **Vue.js 3** - Progressive JavaScript framework
- **Vite** - Next generation frontend tooling
- **Composition API** - Modern Vue.js API

## License

MIT

