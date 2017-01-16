Things to do on the big day:

# GPO (nye.gpolab.bbn.com)

1. Enter maintenance mode

    ```
    sudo geni-manage-maintenance --set-outage \
        "11-Sep-2015 2:00 p.m. UTC: The GENI Portal is down for scheduled maintenance."
    
    sudo geni-manage-maintenance --clear-alert
    ```

1. Disable apache service

    ```
    ??? How ???
    ```

 * See (?) http://askubuntu.com/questions/19320/how-to-enable-or-disable-services

1. Export databases
 * See https://github.com/GENI-NSF/geni-portal/wiki/Data-Migration
 * See https://github.com/GENI-NSF/geni-ch/wiki/Data-Migration
