# Generate the Client

- Get the generator, check releases here https://github.com/OpenAPITools/openapi-generator/releases:
  ```shell
  export GENERATOR_VERSION=7.29.0
  GENERATOR_FILE="openapi-generator-cli-$GENERATOR_VERSION.jar"
  if [ ! -f "$GENERATOR_FILE" ]; then
    wget "https://repo1.maven.org/maven2/org/openapitools/openapi-generator-cli/$GENERATOR_VERSION/$GENERATOR_FILE"
  fi
  ```

- Copy the OpenAPI definition file from a [release](https://github.com/tkhamez/neucore/releases) from
  `web/application-api-3.yml` to `application-api-3.yml`, or fetch it from a running application, e.g.:
  ```shell
  test -f application-api-3.yml && rm application-api-3.yml
  wget https://account.bravecollective.com/application-api-3.yml
  ```

- Delete the `*.go` files and the `docs` directory:
  ```shell
  rm -R *.go docs
  ```

- Generate the client:
  ```shell
  java -jar $GENERATOR_FILE generate -i application-api-3.yml -g go -c openapi-config.json
  ```

- Revert changes in `.gitignore`:
  ```shell
  git checkout .gitignore
  ```

- In `.openapi-generator/FILES`, delete any new lines that starts with `test/`.

- In `README.md`, undo all changes above `# Go API client for neucoreapi`.

- Add changed files:
  ```shell
  git add *.go docs README.md Generate-the-Client.md
  ```

- Commit everything:
  ```shell
  git commit -a -m "Update client"
  ```
