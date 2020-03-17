## Preparation

You will need to obtain a personal access token. [Here is a tutorial on how to do it](https://api.youneedabudget.com/#personal-access-tokens).

## Setup

1. Install docker and docker-compose

2. Create a `docker-compose.yml` file with [this content](https://raw.githubusercontent.com/schurig/ynab-bank-importer/master/docker-compose.yml) _(in case you cloned this repository this file will already exist and you can skip this step)_

2. Create a `config.yml`

```yaml
---
ynab:
  access_token: # ynab access token
  budget_id: # budget_id
  cash_account_id: # optional
accounts:
  - dumper: :n26
    iban: # iban of your n26
    ynab_id: # account id in YNAB
    username: # email
    password: # password
```

Example: [`config.sample.yml`](https://github.com/schurig/ynab-bank-importer/blob/master/config.sample.yml) or have a look in the [documentation of each dumper](https://github.com/schurig/ynab-bank-importer/wiki#supported-dumpers).

_The values should be written in quotes. For example `password: "!mySuperSecret%Password^374"`_.

## Run the script

`docker-compose pull importer && docker-compose run --rm importer`

## Automate it

```sh
# you might need to adjust the path to the project and to the docker-compose executable here
*/15 * * * * cd /home/youruser/.ynab-bank-importer && /usr/local/bin/docker-compose run --rm importer || mail -s "YNAB importer failed" youremail@example.com
```