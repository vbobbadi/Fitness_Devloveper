# Fitness DevLovePer

A web app that watches you exercise through your webcam and counts your reps.

![Home page](docs/home.png)

**When:** mostly built in May 2024, with final fixes in March 2025

## Why we built it

Most fitness apps tell you how to do an exercise and leave it there. They can't tell whether you did it. We wanted one that could, so this app tracks your body with pose detection and only counts a rep when you go through the full movement.

## What it does

- Counts reps live for bicep curls (each arm separately), shoulder presses and squats
- Shows a demo video for each exercise and talks you through the start with text-to-speech
- Lets you sign up with an email verification code, sign in and change your password
- Includes a BMI calculator and a chatbot for questions

![Exercises page](docs/exercise.png)

## How the rep counting works

MediaPipe finds your joints in each webcam frame, and we work out the joint angles from those points. For a bicep curl, your elbow has to open past 160° and then close to under 30° before it counts as one rep. Shoulder presses use the elbow angle and arm distances. Squats use both the knee and hip angles.

## Built with

Python, Django 5, OpenCV, MediaPipe, NumPy, pyttsx3, SQLite, HTML/CSS and Botpress.

## Running it locally

You'll need Python 3.10 or newer and a webcam.

```bash
git clone https://github.com/vbobbadi/Fitness_Devloveper.git
cd Fitness_Devloveper
pip install -r requirements.txt
cp .env.example .env
```

Open `.env` and fill in the three values. The file explains where each one comes from. It's ignored by git, so your keys stay on your machine.

```bash
python manage.py migrate
python manage.py runserver
```

Then open http://localhost:8000.

Sign-up emails go through Gmail, so sign-up only works once the email values are set.

## Known limits

- It opens the webcam on the machine running the server, so it works locally but not as a hosted site.
- Rep counts don't reset until you restart the server.
- Passwords are stored as plain text. This was a learning project, so don't use a real password, and switch to Django's built-in auth before taking it any further.

## Where things are

```
authentication/       sign-up, sign-in and email codes
Home/MP_Models.py     rep counting for each exercise
Home/Detect_Pose.py   webcam feed and angle calculation
Templates/, static/   pages, styles and demo videos
```

## Team

- Karthik Rao Padala ([@KARTHIK-RAO-4572](https://github.com/KARTHIK-RAO-4572))
- Charitha Reddy V
- Sahithi Reddy P
- Venu Gopal Bobbadi ([@vbobbadi](https://github.com/vbobbadi))

This is a copy of the team project. The original is at [KARTHIK-RAO-4572/Fitness_Devloveper](https://github.com/KARTHIK-RAO-4572/Fitness_Devloveper).
