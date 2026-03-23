# Migrations plugin for CakePHP

[![CI](https://github.com/cakephp/migrations/actions/workflows/ci.yml/badge.svg)](https://github.com/cakephp/migrations/actions/workflows/ci.yml)
[![Coverage Status](https://img.shields.io/codecov/c/github/cakephp/migrations/5.x.svg?style=flat-square)](https://app.codecov.io/github/cakephp/migrations/tree/5.x)
[![Software License](https://img.shields.io/badge/license-MIT-brightgreen.svg?style=flat-square)](LICENSE.txt)
[![Total Downloads](https://img.shields.io/packagist/dt/cakephp/migrations.svg?style=flat-square)](https://packagist.org/packages/cakephp/migrations)

This is a Database Migrations system for CakePHP.

The plugin provides a complete database migration solution with support for creating, running, and managing migrations.

This branch is for use with CakePHP **5.x**. See [version map](https://github.com/cakephp/migrations/wiki#version-map) for details.

## Installation

You can install this plugin into your CakePHP application using [Composer](https://getcomposer.org).

Run the following command
```sh
composer require cakephp/migrations
 ```

## Configuration

You can load the plugin using the shell command:

```
bin/cake plugin load Migrations --only-cli
```

If you are using the PendingMigrations middleware, use:
```
bin/cake plugin load Migrations
```

## Documentation

Full documentation of the plugin can be found on the [CakePHP Cookbook](https://book.cakephp.org/migrations/5/).

## Plugin Development

:warning: This section is a work in progress.

Review [CONTRIBUTING.md](.github/CONTRIBUTING.md).

First time setup:

```shell
# Install system level dependencies. (This example uses Homebrew.)
% brew install php composer mysql postgresql sqlite phive

# (Remember to secure and start the services after installation:)
% brew services start mysql
% mysql_secure_installation
% mysql -u root -p
mysql> CREATE DATABASE cake_test; CREATE DATABASE cake_comparison; CREATE DATABASE cake_snapshot;
mysql> CREATE USER IF NOT EXISTS 'root'@'localhost';
mysql> GRANT ALL ON `cake_%`.* TO 'root'@'localhost';
mysql> SET PASSWORD FOR root@localhost='';
mysql> FLUSH PRIVILEGES;
mysql> exit

% brew services start postgresql
% psql postgres
postgres=# CREATE DATABASE cake_test; CREATE DATABASE cake_snapshot_test;
postgres=# \q

% php --version
% composer --version

# (Fork this GitHub repo: https://github.com/cakephp/migrations/fork )

% git clone git@github.com:YOUR_USERNAME/migrations.git

% cd migrations

% git remote add upstream https://github.com/cakephp/migrations.git
```

Development workflow:

```shell
% git checkout -b your-feature-or-fix-branch-name

% composer install

% composer run stan-setup

# (Make your edits.)

# (Make sure you update the documentation as well!)

# (Refer to phpunit.xml.dish for example MySQL, Sqlite and Postgres connections strings.)
% composer run check # (Sqlite: Everything should be green.)

% DB_URL='mysql://localhost/cake_test?timezone=UTC' \
  DB_URL_COMPARE='mysql://localhost/cake_comparison' \
  DB_URL_SNAPSHOT='mysql://localhost/cake_snapshot' \
  composer run check # (MySQL: Everything should be green.)

% DB_URL='postgres://localhost/cake_test?timezone=UTC' \
  DB_URL_SNAPSHOT='postgres://localhost/cake_snapshot_test?timezone=UTC' \
  composer run check # (Posgresql: Everything should be green.)

% git add|commit|push [...]

# (Create a new pull request from your fork's branch.)
```
