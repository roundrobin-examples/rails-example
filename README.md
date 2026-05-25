# Rails Example

A small Rails 8 application you can use as a starting point for a production
web app.

It uses the default Rails stack:

- SQLite for local development
- Puma as the web server
- Importmap, Turbo, and Stimulus for frontend behavior
- Solid Cache, Solid Queue, and Solid Cable

## Requirements

- Ruby 3.4
- Bundler

## Run Locally

Install dependencies:

```sh
bundle install
```

Set up the database:

```sh
bin/rails db:prepare
```

Start the server:

```sh
bin/rails server
```

Open http://localhost:3000.

## Production Start Command

The app includes a `Procfile` so platforms and process managers can discover the
web process:

```Procfile
web: bin/rails server -b 0.0.0.0 -p ${PORT:-3000}
```

When `PORT` is set by the hosting environment, Rails will bind to that port.
