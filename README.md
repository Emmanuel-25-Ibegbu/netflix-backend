# Netflix Clone Backend: Movie API on AWS

![Architecture diagram](docs/images/netflixclone.gif)

The diagram shows the full system, frontend and backend together. This repository is the netflix-backend-api box. It shows the pipeline as it ran for the live deployment, when every push also published the image.

## What this project is

A Spring Boot API that serves the movie catalog for a Netflix clone. It runs as a Docker container on AWS EC2 and reads its data from MongoDB Atlas.

This repository holds the backend. The React site that calls it lives in [netflix-frontend](https://github.com/Emmanuel-25-Ibegbu/netflix-frontend).

## Architecture

- The backend container listens on port 8080 and connects to MongoDB Atlas over the internet.
- The connection string is passed in when the container starts. It is never stored in the code.
- Amazon ECR stores the backend image.
- Portainer pulls the image and runs it next to the frontend as one Docker Compose stack on EC2.
- The container restarts automatically if it stops.

## API

| Method | Path | What it does |
| --- | --- | --- |
| GET | /api/v1/movies | Returns every movie |
| GET | /api/v1/movies/{imdbId} | Returns one movie by its IMDb ID |
| POST | /api/v1/reviews | Adds a review to a movie. Send reviewBody and imdbId as JSON |

## AWS and other services used

- AWS EC2 (Ubuntu 24.04) hosts the containers
- Amazon ECR stores the Docker images
- AWS IAM gives the pipeline its own user, separate from any personal login
- MongoDB Atlas stores the movies and reviews
- Docker builds the image in two stages, so the final image carries only Java and the app
- Portainer manages the stack through a web interface
- GitHub Actions builds, tests and publishes the image

## How I built it

1. Moved the backend into its own repository and renamed the Java package and Maven project.
2. Created the MongoDB Atlas cluster and pointed the app at it through the MONGODB_URI environment variable.
3. Replaced the original Dockerfile with a two-stage build.
4. Created a dedicated IAM user for the pipeline and stored its keys as encrypted GitHub secrets.
5. Created a private, encrypted ECR repository for the image.
6. Deployed the container on EC2 through Portainer and checked it with logs and direct API calls.

## Pipeline

Every push to main compiles the app, runs the startup test and checks that the Docker image builds. This part needs no cloud access.

Publishing to ECR is a separate job that I start by hand from the Actions tab. It needs three repository secrets: AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY and AWS_REGION.

## Problems I hit and how I fixed them

### The API was unreachable

- Cause: The compose file sent port 8080 to container port 5000, but Spring Boot listens on 8080.
- Fix: Changed the mapping to 8080:8080. The API then returned movie data from Atlas.

### Database credentials were in the repository

- Cause: A credentials file from the early setup had been committed with the code.
- Fix: Removed the file, moved the connection string to an environment variable and set Git to ignore every .env file.

### Portainer could not find the image

- Cause: The editor removed the AWS account prefix from image names without quotes.
- Fix: Wrapped each image name in single quotes.

## Results

- The API returned the movie catalog from MongoDB Atlas to the live site.
- The pipeline built the image and pushed it to ECR at about 191 MB compressed.
- Both containers ran under one Portainer stack on EC2.

The AWS deployment has since been shut down to save cost. The steps below run the API on your own machine.

## Run it locally

You need Docker and a MongoDB database.

Load the sample movies:

```bash
mongoimport --uri "YOUR_CONNECTION_STRING" --db movies --collection movies --jsonArray --file _data/movies.json
```

Build and start the API:

```bash
docker build -t netflix-backend .
docker run -p 8080:8080 -e MONGODB_URI="YOUR_CONNECTION_STRING" netflix-backend
```

Then open http://localhost:8080/api/v1/movies

## Next improvements

- Limit MongoDB Atlas network access to the server address.
- Replace the stored AWS keys with short-lived GitHub OIDC credentials.
- Upgrade Spring Boot from 3.0.1 to a supported version.

## Credits

The application code started from a course-provided streaming app template. The database setup, image build, pipeline, deployment and fixes above are my work.

## Author

Emmanuel Ibegbu, Cloud Security and DevOps Engineer
