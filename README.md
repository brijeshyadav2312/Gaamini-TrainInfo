# Gaamini TrainInfo

A React utility application for looking up Indian Railways information, including **PNR status** checks and **train search** with copy-to-clipboard convenience.

## Features

- **PNR Status Lookup:** Dedicated PNR check component (`Pnr.js`).
- **Train Search:** Search trains and view route/status details (`Search.js`).
- **Copy to Clipboard:** Quickly copy reference numbers using `react-copy-to-clipboard`.
- **Multi-Page Navigation:** Seamless switching powered by React Router DOM.

## Tech Stack

- **Framework:** React (Create React App)
- **Routing:** React Router DOM
- **HTTP Client:** Axios
- **Utilities:** `lodash`, `react-copy-to-clipboard`
- **Styling:** Custom CSS

## Getting Started

```bash
git clone https://github.com/brijeshyadav2312/Gaamini-TrainInfo.git
cd Gaamini-TrainInfo
npm install
npm start
```

### Build for Production

```bash
npm run build
```

## Project Structure

```text
src/
├── components/   # Navbaar, Search, Pnr, Footer
├── App.js        # Route setup
└── App.css       # Application styles
```
