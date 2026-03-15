# Photo Gallery Web App


This project is a **Photo Gallery Web Application built using React, Vite, and Tailwind CSS**.
The application fetches photos from a public API, displays them in a responsive grid layout, allows users to search photos by author name, and lets users mark photos as favourites.

---

## Tech Stack

* React (Functional Components + Hooks)
* Vite
* Tailwind CSS
* JavaScript
* Picsum Photos API

---

## Features

### 1. Fetch Photos from API

* Photos are fetched from the **Picsum Photos API**.
* The application loads **30 photos on initial render**.
* Displays:

  * Loading spinner while fetching
  * Error message if the API request fails

API Used:

```
https://picsum.photos/v2/list?limit=30
```

---

### 2. Responsive Photo Grid

Photos are displayed in a responsive layout:

| Screen Size | Columns   |
| ----------- | --------- |
| Desktop     | 4 columns |
| Tablet      | 2 columns |
| Mobile      | 1 column  |

Each photo card includes:

* Image
* Author name
* Favourite (heart) button

---

### 3. Search Filter

A search input allows filtering photos **in real time**.

* Filters photos by **author name**
* No page reload
* No additional API calls
* Filtering is done on the **already fetched dataset**

---

### 4. Favourites Feature

Users can mark photos as favourites.

Implementation details:

* Managed using **React useReducer**
* Heart icon toggles favourite state
* Favourite photos are **persisted in localStorage**
* Favourites remain saved after page refresh

---

### 5. Custom Hook — `useFetchPhotos`

All API logic is extracted into a custom hook.

```
useFetchPhotos()
```

Returns:

* `photos`
* `loading`
* `error`

This keeps **data fetching logic separate from UI components**.

---

### 6. Performance Optimization

Two React performance hooks are used:

#### useCallback

Used for the **search input handler** to prevent unnecessary function recreation on every render.

#### useMemo

Used to compute the **filtered photos list** efficiently and avoid recalculating it on every render.

---

## Project Structure

```
src/
│
├── components/
│   ├── Gallery.jsx
│   └── PhotoCard.jsx
│
├── hooks/
│   └── useFetchPhotos.js
│
├── reducer/
│   └── favouritesReducer.js
│
├── App.jsx
└── main.jsx
```

---

## Installation & Setup

Clone the repository:

```
git clone https://github.com/AkshuDevelop/Photo-Gallery.git
```

Go to project directory:

```
cd photo-gallery
```

Install dependencies:

```
npm install
```

Start development server:

```
npm run dev
```

The app will run at:

```
http://localhost:5173
```


## Author

Akshat Kumar
GitHub: https://github.com/AkshuDevelop

---

## Assignment Notes


The goal of this assignment was to demonstrate:

* React fundamentals
* Custom hooks
* State management with reducers
* Performance optimization
* Responsive UI development
