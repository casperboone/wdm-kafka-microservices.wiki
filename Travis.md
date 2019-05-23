Stage 1: For each service
  - `./gradlew assemble` Build jar
  - `./gradlew check` Run tests

Stage 2: For each service
  - `docker build` Build docker image
  - `docker push` Pushes to all relevant tags

Stage 3:
  - `docker-compose up -d` Starts everything
  - `./gradlew end-to-end-test` Runs tests in end-to-end