compose.yml
version: '3.8'
services:
  backend:
    image: sarthaksharma2809/todo-mern:backend
    ports:
      - "4000:4000"
    environment:
      - MONGO_URI=mongodb://mongo:27017/notes_db
    depends_on:
      - mongo
  frontend:
    image: sarthaksharma2809/todo-mern:frontend
    ports:
      - "5173:5173"
    depends_on:
      - backend
      - mongo
  mongo:
    image: mongo:latest
    ports:
      - "27017:27017"
  docker-compose.yml 
  version: '3.8'

services:
  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile.backend
    working_dir: /app
    ports:
      - "4000:4000"
    volumes:
      - ./backend:/app
    command: npm start
    depends_on:
      - mongo
    restart: always

  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile.frontend
    working_dir: /app
    ports:
      - "5173:5173"
    volumes:
      - ./frontend:/app
    command: npm run dev
    depends_on:
      - backend
    restart: always

  mongo:
    image: mongo:6.0
    ports:
      - "27017:27017"
    volumes:
      - mongo-data:/data/db
    restart: always

volumes:
  mongo-data:

<img width="479" height="617" alt="Screenshot 2025-09-23 130320" src="https://github.com/user-attachments/assets/b648eddb-2e57-47e4-9189-e025459ddbe6" />
<img width="1919" height="1027" alt="Screenshot 2025-09-23 125759" src="https://github.com/user-attachments/assets/113ee2a7-9853-4621-830f-6c468a64a79b" />
<img width="1915" height="1022" alt="Screenshot 2025-09-23 124620" src="https://github.com/user-attachments/assets/b1774229-9cef-40e2-81d5-3c258e4266e9" />

