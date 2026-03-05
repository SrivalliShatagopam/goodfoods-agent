# GoodFoods Agent 🍽️🤖

GoodFoods Agent is a conversational AI application that helps users explore restaurants, check availability, and manage table bookings through a simple command-line interface.

## Features

* Browse available restaurants
* Check table availability
* Book a restaurant table
* View existing bookings
* Conversational interaction with an AI agent

## Project Structure

```
GoodFoods-Agent-main/
│
├── agent/
│   ├── conversation_engine.py
│   ├── prompt_library.py
│   └── toolkit.py
│
├── data/
│   ├── bookings_list.json
│   ├── restaurant_list.json
│   └── service_api.py
│
├── app_goodfoods.py
├── start.py
├── requirements.txt
└── readme.md
```

## Installation

```
git clone https://github.com/GaurPeeyush/GoodFoods-Agent.git
cd GoodFoods-Agent
pip install -r requirements.txt
```

## Run the Project

```
python start.py
```

## Tech Stack

* Python
* JSON (for data storage)
* Agent-based architecture
