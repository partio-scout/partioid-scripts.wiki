PartioID contains three export scripts that can be used to generate CSV files for Office 365 provisioning. These can be found from the `export-scripts` folder. The export scripts are following:

* `export_new.sh`: exports new users that have been created after the previous run
* `export_upd.sh`: exports updated users that have been updated after the previous run
* `export_del.sh`: exports removed users that have been removed after the previous run

Only users whose `upn` column is set are output by the scripts that output new and updated users. If users `upn` column value is unset, the user is assumed to be removed.

In order to run the scripts, the `SIMPLESAML_PASSWORD` environment variable must be set:

```
export SIMPLESAML_PASSWORD=password
```

Data is output to following kind of files:
* New users: `Uudet_<timestamp>.csv`, e.g. `Uudet_20151214115122.csv`
* Updated users: `Muokatut_<timestamp>.csv`, e.g. `Muokatut_20151214115124.csv`
* Removed users: `Poistetut_<timestamp>.csv`, e.g. `Poistetut_20151214115127.csv`

The output files have no header line. The fields are separated by `,` and there are no quotation marks around the field values. All the files use the same column format which is described below:

| Column | Description | Example Value |
| ----- | ----- | ----- |
| membernumber | User's membernumber | 9823459 |
| upn | User's Office365 upn | aapo.kiilunen@scout.fi |
| firstname | User's first name | Aapo |
| lastname | User's last name | Kiilunen |
| email | User's email address | aapo.kiilunen@partio.fi |
| postalcode | User's postal code | 00100 |
| is_suspended | Boolean variable defining whether user is suspended | 0 |
| is_o365_suspended | Boolean variable defining whether user's Office 365 account should be suspended | 0 |

Following is an example row:

```
9823459,aapo.kiilunen@scout.fi,Aapo,Kiilunen,aapo.kiilunen@partio.fi,00100,0,0
```

If the value in a field is not populated, value NULL is output.
