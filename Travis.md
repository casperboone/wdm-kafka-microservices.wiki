Stage 1:
  - `./gradlew assemble`
  - `./gradlew check`
  - `docker build`
  - `docker push` Pushes to all relevant tags

Stage 2:
  - `docker-compose up -d`
  - `./gradlew end-to-end-test`