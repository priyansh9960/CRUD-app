# CRUD App

A simple Create, Read, Update, Delete application built with vanilla JavaScript and localStorage.

## Features

- Create new items with title and description
- Edit existing items
- Delete items with confirmation
- Data persists in localStorage
- Responsive design
- Clean, minimal interface

## Tech Stack

- HTML5
- CSS3 (with custom properties)
- Vanilla JavaScript (ES6+)
- localStorage for data persistence

## Getting Started

Simply open `index.html` in your web browser. No build process or dependencies required.

## Usage

1. **Create**: Fill in the title and description fields, then click "Save"
2. **Read**: View all items in the list on the right side
3. **Update**: Click "Edit" on any item to modify it
4. **Delete**: Click "Delete" on any item to remove it (with confirmation)

## Data Structure

Each item is stored as:
```javascript
{
  id: "timestamp-random",
  title: "Item title",
  description: "Item description", 
  createdAt: timestamp
}
```

## Deployment

This app is a static site and can be deployed to any static hosting service like:
- Vercel
- Netlify
- GitHub Pages
- Surge.sh

## License

MIT
