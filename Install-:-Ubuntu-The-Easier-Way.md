# Ubuntu 16.04 : The Easier Way

<b>VIDEO TUTORIAL :</b> https://www.youtube.com/watch?v=CZSKV5gRd90

1. Open `Terminal`.

2. Download Shinobi with `wget` if you don't have `git` installed.
    - Do this only if you haven't already downloaded the files.

    ```
    wget https://github.com/moeiscool/Shinobi/tarball/master
    ```

3. Untar the downloaded file. The extracted directory is the shinobi directory.

    ```
    tar -xzf master
    ```

4. Rename the directory for easier access. The extracted folder name will be different. `moeiscool-Shinobi-XXXXXXX` is only an example.

    ```
    mv moeiscool-Shinobi-XXXXXXX shinobi
    ```
    
5. Open Shinobi directory.

    ```
    cd shinobi
    ```
    
6. Make INSTALL.sh an executable file.

    ```
    chmod +x INSTALL.sh
    ```
    
7. Execute `INSTALL.sh`. Run :

    ```
    ./INSTALL.sh
    ```
    
8. Packages will be installed. MySQL will ask to create a password on first installation.

9. Then the installer will ask you for the credentials created. The default username is usually `root`.

10. Copy `conf.sample.json` as another file named `conf.json`.
    
    ```
    cp conf.sample.json conf.json
    ```
11. Set your timezone in `conf.json`. **This is important if your event times are not matching.**

    ```
    "utcOffset":"-0800"
    ```
12. Edit `conf.json` to reflect your sql credentials. I don't reccommend using root.
    
    ```
    nano conf.json
    ```

13. After installation is complete

    ```
    pm2 start camera.js
    ```

14. Open up `http://localhost:8080` in your browser.
    - *Note :* if you are installed on a remote computer open up the IP in your web browser.
        - `Username : ccio@m03.ca`
        - `Password : password`

- To get your IP you can run the following command.

    ```
    ifconfig
    ```