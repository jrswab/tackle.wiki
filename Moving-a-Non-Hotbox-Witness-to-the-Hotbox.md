1. Disable your witness
    * `update_witness "username" "url" "SMK1111111111111111111111111111111114T1Anm" {} true`
    * Replace `username` and `url` with your information.
    * Copy and paste the command into the CLI_Wallet.
    * Wait for it to broadcast. You will see some yellow words scroll by and then a group of grayish-white text.
2. Close your wallet with `ctrl+d` if open.
3. Shut down smoked with `ctrl+c`.
4. Make a copy of your smoke directory:
   - `cp -r wls ~/wlsbackup`
5. [Download the latest release of setup.sh](https://github.com/jrswab/tackle/releases)
   - `wget https://github.com/jrswab/tackle/releases/download/v1.0.0/setup.sh`
   - Change `v1.0.0` to the most recent version as listed on the releases page.
6. Run the script `sh setup.sh`
7. Once completed; logout and log in as the new user you created during the setup.
8. Make a Tackle Directory: `mkdir tackle`
8. Open the Tackle directory: `cd tackle`
9. `./run.sh`
    * To specify ports just add them to the end eg. `./run.sh 20001 28090`
    * If no ports are specified the script will expose port 2001 to 20001 and port 8090 to 28090.
10. Leave Tackle `ctrl+c` (twice)
11. Remove the docker instance
   - `docker rm Tackle`
12. Delete the created wls directory
   - `rm -rf wls`
   - !Make sure you are in the Tackle directory we created before running this command!
13. Copy your backed up smoke directory to it's new location
   - `cp ~/wlsbackup ~/tackle/wls`
14. `./run.sh`
15. `./whaled.sh` and wait for your witness to catch up with the chain.
16. `ctrl+b 1` to change to the wallet window.
17. `./wallet.sh`
18. Unlock the wallet with your secret passphrase.
19. Re-enable your witness.
20. Lock your wallet (whaled will run fine even if the wallet is locked and it's safer)

To get back to the smoked screen to see the blocks fall into place type `ctrl+b 0`.