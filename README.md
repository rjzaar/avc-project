# AV Commons Project Template

This is the project template for AV Commons, a collaborative workflow platform built on Open Social.

## Requirements

- PHP 8.1 or higher
- Composer 2.x
- DDEV (recommended for local development)

## Installation

### Using NWP Install Script (Recommended)

```bash
./install.sh avc mysite
```

### Manual Installation

```bash
# Create project
composer create-project nwp/avc-project mysite --repository='{"type":"composer","url":"https://git.nwpcode.org/api/v4/group/nwp/-/packages/composer/packages.json"}' --no-interaction

cd mysite

# Configure DDEV
ddev config --project-name=mysite --project-type=drupal10 --docroot=html --php-version=8.2

# Start DDEV
ddev start

# Install Drupal
ddev drush site:install avc --account-name=admin --account-pass=admin -y
```

## Directory Structure

```
mysite/
├── composer.json          # Project dependencies
├── html/                  # Webroot
│   ├── core/              # Drupal core (via Composer)
│   ├── modules/
│   │   └── contrib/       # Contributed modules
│   ├── profiles/
│   │   └── contrib/
│   │       └── avc/       # AVC profile
│   ├── themes/
│   │   └── contrib/       # Contributed themes
│   └── sites/
│       └── default/
│           ├── files/     # Public files
│           └── settings.php
├── config/
│   └── sync/              # Configuration sync directory
├── private/               # Private files (outside webroot)
├── vendor/                # Composer packages
└── drush/                 # Drush commands
```

## Configuration

### Private Files

Create a `private/` directory and configure in `settings.php`:

```php
$settings['file_private_path'] = '../private';
```

### Config Sync

Configure in `settings.php`:

```php
$settings['config_sync_directory'] = '../config/sync';
```

## Development

### Adding Modules

```bash
ddev composer require drupal/module_name
ddev drush en module_name
```

### Exporting Configuration

```bash
ddev drush cex
```

## Documentation

- [AV Commons User Guide](/help/user-guide)
- [Open Social Documentation](https://www.getopensocial.com/documentation)
- [Drupal Documentation](https://www.drupal.org/docs)

## License

GPL-2.0-or-later
