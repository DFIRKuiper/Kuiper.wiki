# Kuiper Update

Anayst can check new release for Kuiper from the platform, and update using the python script **Kuiper-update.py**, the current version for running Kuiper stored on the **configuration.yaml** 

```yaml
Git:
    git_url_release : 'https://api.github.com/repos/DFIRKuiper/Kuiper/releases/latest' # url for kuiper to check update
    k_version       : "v2.0.0"  # current version of kuiper
```

## Check New Updates

From the platform go to `Settings > About` then click `Check Update`, there is a new release it will show the release number, otherwise will show `Kuiper is up-to-date`

![about page](https://github.com/DFIRKuiper/Kuiper/blob/master/img/v2.0.0/about_page.png?raw=true)

## Update Kuiper

To update Kuiper to new release (if avaliable) use the script **Kuiper-update.py**, the script will check the latest release from the URL `https://api.github.com/repos/DFIRKuiper/Kuiper/releases/latest`, then download the new release and deompress it (overwrite previous files)

**Note**: the **configuration.yaml** file will be over-written, so take a backup of the file and after updating to the new release, make sure to configure the file again based on your customization (do not over-write it since thes might affect the new release) 

### Kuiper-update.py Usage

```
Specifiy the options -c (check_update) or -u (update)
usage: Python script tool to update Kuiper [-h] [-c] [-u] [-p PACKAGE] [-q]

optional arguments:
  -h, --help  show this help message and exit
  -p PACKAGE  The path of update package, if not specified it will download it
              from Github
  -q          Don't print the update log messages

Required [choose one]:
  -c          Check if update avaliable from Github
  -u          Update Kuiper
```



# Release Notes
To download the PDF release notes for the versions:
- [Version 2.0.0](https://mega.nz/file/qs9V3YgL#A8H6VEUloyeNnthVV95u_23au4bQwt7RlXPZsJzOYwE) 




