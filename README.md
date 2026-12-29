# Attendance Monitoring System

## Description
A web app for adding students, marking them Present, Late or Absent by date, viewing a daily summary and downloading it as CSV.
Data is saved in the browser (localStorage), so it is not shared between devices.

## Technologies
HTML, CSS, JavaScript, Nginx, Docker, GitHub

## Run with Docker
    docker build -t my-application .
    docker run -d -p 8080:80 --name my-container my-application

Open http://localhost:8080 (or http://SERVER-IP:8080 on a server).
