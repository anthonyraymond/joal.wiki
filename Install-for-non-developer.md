# Install Java 8
Head to [Java 8 download page][java-download] and download the right version for your environment (windows / mac or unix).

# Download the config folder

Go to your home folder :<br>
 - Windows : C:/Users/< your name here >
 - Unix    : /home/< your-name-here >

Create a new folder named `joal-conf` then head to [project page][project-page] and download the project (see image below).<br>
![Download button][img-download]

When downloaded, open *master.zip* and extract **the content of** `joal-master/resources` folder to your `joal-conf`.



# Download joal executable
Head to the [release page][release-page] and download the latest `jack-of-all-trades-X.X.X.jar`, then put that file in your `joal-conf` folder.

# How to use

### Add some torrent to seed
To start seeding, you need to add some of your private tracker `.torrent` files to `joal-conf/torrents`.<br>
To keep your account safe, each time a torrent reach 0 peers, it is automatically moved from `joal-conf/torrents/` to `joal-conf/torrents/archived` folder. So, you'll have to add some new torrents over time to keep seeding.

### Launch
Open a terminal and type the following:
```sh
java -jar <PATH-TO-JOAL-CONF>/jack-of-all-trades.X.X.X.jar <PATH-TO-JOAL-CONF>
```
 - Replace `<PATH-TO-JOAL-CONF>` by the **full path** to joal-conf folder.
 - Replace `X.X.X` by your joal version.

The executable should now start seeding, and you'll see something like this:<br>
![Seeding example][img-seed]

[java-download]: http://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html
[project-page]: https://github.com/anthonyraymond/joal
[release-page]: https://github.com/anthonyraymond/joal/releases

[img-seed]: https://image.noelshack.com/fichiers/2017/09/1488398561-demo-joal.png
[img-download]: https://image.noelshack.com/fichiers/2017/13/1491041654-capture.png