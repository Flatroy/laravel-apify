# Laravel Apify Package

[![Latest Version](https://img.shields.io/packagist/v/flatroy/laravel-apify.svg)](https://packagist.org/packages/flatroy/laravel-apify)
[![Tests](https://github.com/Flatroy/laravel-apify/actions/workflows/run-tests.yml/badge.svg?branch=main)](https://github.com/Flatroy/laravel-apify/actions/workflows/run-tests.yml)
[![License](https://img.shields.io/packagist/l/flatroy/laravel-apify.svg)](LICENSE)

A Laravel package for integrating with the [Apify](https://apify.com) web scraping and automation platform.

## Requirements

- PHP 8.2 or higher (Laravel 13 needs PHP 8.3 or higher)
- Laravel 12 or 13
- Guzzle 7 or 8

## Installation

Install the package via Composer:

```bash
composer require flatroy/laravel-apify
```

The package will automatically register its service provider and facade.

## Configuration

Add your Apify API token to your `.env` file:

```env
APIFY_API_TOKEN=your_apify_api_token_here
```

You can find your API token in your [Apify account settings](https://console.apify.com/settings/integrations).

To change other settings, publish the configuration file:

```bash
php artisan vendor:publish --tag=apify-config
```

## Usage

### Quick Start

Run an actor, wait for it, and read its results:

```php
use Apify\Laravel\Facades\Apify;

$items = Apify::runActorSyncDataset('apify~website-content-crawler', [
    'startUrls' => [['url' => 'https://example.com']],
    'maxCrawlPages' => 1,
    'proxyConfiguration' => ['useApifyProxy' => true],
]);

foreach ($items as $item) {
    echo $item['url'];
}
```

Write actor names with a tilde: `apify~web-scraper`, not `apify/web-scraper`. An actor ID also works. Each actor has its own input fields, which are listed on its page in the [Apify Store](https://apify.com/store).

### Using Dependency Injection

```php
use Apify\Laravel\ApifyClient;

class ScrapingService
{
    public function __construct(private ApifyClient $apify)
    {
    }

    public function scrapeWebsite(string $url): array
    {
        return $this->apify->runActorSyncDataset('apify~website-content-crawler', [
            'startUrls' => [['url' => $url]],
            'proxyConfiguration' => ['useApifyProxy' => true],
        ]);
    }
}
```

## Available Methods

### Running Actors

```php
// Start a run and wait up to 60 seconds for it to finish
$run = Apify::runActor('actor-id', $input, [
    'waitForFinish' => 60, // seconds, 60 is the default and the API maximum
    'memory' => 512,       // MB
]);

$run['data']['status'];           // for example SUCCEEDED or RUNNING
$run['data']['defaultDatasetId']; // pass this to getDataset()

// Start a run without waiting
$run = Apify::runActor('actor-id', $input, [
    'waitForFinish' => 0
]);
```

`runActor()` can return before the run has finished, so check the status before you read the results. For a longer run, poll it, preferably in a queued job:

```php
$run = Apify::runActor('actor-id', $input, ['waitForFinish' => 0]);

while (in_array($run['data']['status'], ['READY', 'RUNNING'], true)) {
    sleep(10);
    $run = Apify::getActorRun($run['data']['id']);
}

if ($run['data']['status'] === 'SUCCEEDED') {
    $items = Apify::getDataset($run['data']['defaultDatasetId']);
}
```

These options work with `runActor()`, `runActorSync()` and `runActorSyncDataset()`:

| Option | Meaning |
|---|---|
| `timeout` | Time limit for the run, in seconds |
| `memory` | Memory for the run, in MB |
| `build` | Actor build to run, for example `latest` |
| `maxItems` | Maximum number of items to pay for (pay-per-result actors) |
| `maxTotalChargeUsd` | Maximum total cost of the run, in USD |
| `webhooks` | Webhooks for this run, see below |

`waitForFinish` works with `runActor()` only.

### Webhooks

Instead of polling, let Apify call your app when the run ends:

```php
Apify::runActor('actor-id', $input, [
    'waitForFinish' => 0,
    'webhooks' => [[
        'eventTypes' => ['ACTOR.RUN.SUCCEEDED', 'ACTOR.RUN.FAILED', 'ACTOR.RUN.ABORTED', 'ACTOR.RUN.TIMED_OUT'],
        'requestUrl' => 'https://your-app.com/webhooks/apify',
    ]],
]);
```

### Running Actors Synchronously

For actors that complete in under 5 minutes, use synchronous methods to get results directly:

```php
// Run actor and get OUTPUT from key-value store
$output = Apify::runActorSync('actor-id', [
    'url' => 'https://example.com'
]);

// Run actor and get dataset items directly
$items = Apify::runActorSyncDataset('actor-id', [
    'url' => 'https://example.com'
], [
    'fields' => ['title', 'price'],
    'limit' => 100,
]);
```

**Note:** Synchronous endpoints have a 300-second timeout. If your actor takes longer, use `runActor()` with polling instead.

### Working with Datasets

```php
// Get all items from a dataset
$items = Apify::getDataset('dataset-id');

// Get items with pagination
$items = Apify::getDataset('dataset-id', [
    'limit' => 100,
    'offset' => 200
]);

// Get specific fields only
$items = Apify::getDataset('dataset-id', [
    'fields' => ['title', 'url', 'price']
]);
```

### Key-Value Stores

```php
// Get a record from key-value store
$record = Apify::getKeyValueStore('store-id', 'record-key');

// Set a record in key-value store
Apify::setKeyValueStore('store-id', 'record-key', [
    'data' => 'value'
]);

// Store binary data
Apify::setKeyValueStore('store-id', 'image.jpg', $binaryData, 'image/jpeg');
```

### Actor Runs Management

```php
// Get actor run details
$run = Apify::getActorRun('run-id');

// Abort a running actor
$result = Apify::abortActorRun('run-id');
```

### Listing Actors

```php
// List the actors you created or used
$actors = Apify::listActors();

// List only the actors you created
$myActors = Apify::listActors(['my' => true]);

// Paginated listing
$actors = Apify::listActors([
    'limit' => 50,
    'offset' => 100
]);
```

### Account

```php
// Get the account that owns the API token
$user = Apify::getUser();
```

## Error Handling

The package throws `ApifyException` for API errors and network failures, such as timeouts:

```php
use Apify\Laravel\ApifyException;

try {
    $result = Apify::runActor('invalid-actor-id');
} catch (ApifyException $e) {
    Log::error('Apify error: ' . $e->getMessage());
}
```

`$e->getCode()` is the HTTP status, for example `401` for a bad token. It is `0` when Apify sent no response.

## Configuration Options

| Key | Environment variable | Default |
|---|---|---|
| `api_token` | `APIFY_API_TOKEN` | none, required |
| `timeout` | `APIFY_TIMEOUT` | `30` seconds |
| `base_uri` | `APIFY_BASE_URI` | `https://api.apify.com/v2/` |

`timeout` limits each API request. Calls that wait for an actor run stay open longer when they need to.

The file also contains `default_actor_options`, `webhook_url` and `webhook_events`. The package does not use them yet, so pass these options with each call.

## Testing

```bash
composer test
composer analyse
composer format
```

## Contributing

Issues and pull requests are welcome on [GitHub](https://github.com/Flatroy/laravel-apify). Run the three commands above before you open a pull request.

## Security

Please [report security problems privately](https://github.com/Flatroy/laravel-apify/security/advisories/new), not in a public issue.

## License

The MIT License (MIT). See the [license file](LICENSE).
