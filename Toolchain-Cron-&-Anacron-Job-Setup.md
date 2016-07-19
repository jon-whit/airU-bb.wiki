### Cron Job(s)
To add the system Cron Jobs for the toolchain, enter the `crontab -e` command at the stations terminal interface and add the following entries (omitting the descriptions):

```*/1 * * * * python /root/GitHub/airU-bb/data-gather.py``` - Samples the sensor (occurs every minute).

```*/90 * * * * python /root/GitHub/airU-bb/data-upload.py``` - Uploads any data collected in *Field mode* which has not been uploaded yet (occurs every 90 minutes).

### Anacron Job(s)
To add the system Anacron Job(s) for the toolchain, append the entries below (omitting the descriptions) to the `/etc/anacrontab` file:

```365	10	cron.clean	--report	python /root/GitHub/airU-bb/data-clean.py``` - Cleans any residual data (occurs every year).