# Setting Up Development Environment

This guide will help you setup the development environment for both the app and the backend:<br>

## App:
WIP

## Backend:

### Pre-Requisites:
* [Docker Desktop](https://www.docker.com/products/docker-desktop/)

### Setup Steps (_2_) 
1. Clone the repository using `git clone https://github.com/KreakTech/backend`
2. Install Docker Desktop, as highlighted in prerequisites.
3. Locate the `.env.example` file in the main directory, duplicate it, and rename it to `.env`, edit any information you wish.
4. Write `docker-compose up` into `cmd` or in any terminal this may take a while on the first go as all the dependancies are being downloaded.
5. You can verify the instances are now up by typing `docker ps` into `cmd` or `terminal`.
6. You're now all setup!

### FAQ
1. How to exit the instance (turn off the backend)? CTRL+C (Win) or CMD+C (Mac).
2. How to enable hot-restart? It is already enabled with the dev environment, just save your changes and the server will auto restart.
3. How to push to production? You don't need to do anything special. We have setup an auto-deploy script, which builds the prod docker image, pushes it to dockerhub, and brings the prod-server upto date. This script is triggered when a PR is merged into master.


# Common Enums:

```java
public class Enum {
	public enum MapWaypointType {
		BUILDING, CAFE, BUS_STOP, MARKET, UTILITY
	}

	public enum Language {
		EN, TR
	}

	public enum MealType {
		BREAKFAST, LUNCH, DINNER
	}

	public enum PhysicalStatus {
		ONLINE, FACETOFACE
	}

	public enum EventType {
		DAILY_MEAL, ANNOUNCEMENT, STUDENT_ACTIVITIES
	}

}
```

# Backend API Endpoint Documentation:
The documentation is currently deployed [here](http://34.91.101.206:8080/swagger-ui/index.html).