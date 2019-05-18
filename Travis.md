Stage 1: For each service
  - `./gradlew assemble` Build jar
  - `./gradlew check` Run tests
  - `docker build` Build docker image
  - `docker push` Pushes to all relevant tags

Stage 2:
  - `docker-compose up -d` Starts everything
  - `./gradlew end-to-end-test` Runs tests in end-to-end