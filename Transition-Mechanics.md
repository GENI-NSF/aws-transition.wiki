Things to do on the big day:

# AWS Portal & Clearinghouse

1. ~~Snapshot both AWS hosts~~ - Done.

1. Set maintenance mode

 * _N.B. This is a manual process on the AWS clearinghouse host_

    ```
    # Portal:
    sudo geni-manage-maintenance --set-outage \
        "18-Jan-2017 3:00 p.m. UTC: The GENI Portal is down for scheduled maintenance."

    # Clearinghouse:
    sudo sh -c 'echo "18-Jan-2017 3:00 p.m. UTC: The GENI Portal is down for scheduled maintenance." > /etc/geni-chapi/geni_maintenance_outage.msg'
    ```

# GPO (nye.gpolab.bbn.com)

1. Enter maintenance mode

    ```
    sudo geni-manage-maintenance --set-outage \
        "18-Jan-2017 3:00 p.m. UTC: The GENI Portal is down for scheduled maintenance."
    
    sudo geni-manage-maintenance --clear-alert
    ```

1. Shutdown and Snapshot
 * As always

1. Start DNS transition
 * ch.geni.net: 52.207.161.119
 * portal.geni.net: 54.80.225.141

1. Disable apache service

    ```
    # This should do it:
    update-rc.d -f apache2 remove
    ```

 * Another method: http://askubuntu.com/questions/19320/how-to-enable-or-disable-services
 * Reboot to test

1. Export databases
 * See https://github.com/GENI-NSF/geni-portal/wiki/Data-Migration
 * See https://github.com/GENI-NSF/geni-ch/wiki/Data-Migration

# AWS Portal & Clearinghouse

1. Import databases

1. Test, Test, Test

1. Clear maintenance mode

 * _N.B. This is a manual process on the AWS clearinghouse host_

    ```
    # Portal:
    sudo geni-manage-maintenance --clear-outage

    # Clearinghouse:
    sudo rm /etc/geni-chapi/geni_maintenance_outage.msg
    ```
