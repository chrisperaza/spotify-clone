# Spotify Clone

Full-stack online music player. It features seamless real-time audio playback and a responsive design adapted for both desktop and mobile.

This application helped me learn and put into practice how to develop and integrate the frontend and backend of the program.

💻 **Live Demo:** [Spotify Clone Website ↗](https://spotify-clone-hllg.onrender.com/)

![Spotify Clone Preview](https://res.cloudinary.com/dx29auvvm/image/upload/v1797564152/spotify-clone-portfolio-cover-2_nigacv.png)

## ✨ Features

- Plays audio in real time
- Fully responsive; can be used on both desktop and mobile
- Features a highly intuitive, user-friendly design, similar to the official Spotify app

## 📦 Installation

### Prerequisites

Before installing and running the project, make sure you have the following:

- **Node.js** (LTS version recommended)
- **npm** (included with Node.js)
- **Git** to clone the repository
- **MongoDB** (a local instance or a free MongoDB Atlas account)
- **Modern web browser** (Chrome, Firefox, Edge, Safari, etc.)

### Environment Variables

This project uses separate `.env` files for the server and the client. **Do not commit real `.env` files to the repository**; use the provided `.env.example` templates instead.

From the project root, copy the templates:

```bash
cp back-end/.env.example back-end/.env
cp front-end/.env.example front-end/.env
```

### Steps to Run Locally

> [!NOTE]
> This project uses an automated script that installs dependencies (for both the frontend and backend) and builds the React application in a single step. So, you don't need to run _npm install_, just follow the steps below.

**1 -** Clone the project and navigate to the root folder:

```bash
git clone https://github.com/chrisperaza/spotify-clone.git
```

```bash
cd spotify-clone
```

**2 -** Run the following at the root to install dependencies and build the project:

```bash
npm run build
```

**3 -** Navigate to the frontend directory and start the development server:

```bash
cd front-end
```

```bash
npm run dev
```
