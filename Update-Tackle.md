## Updating a Witness
1. Disable your witness
   - `update_witness "username" "url" "SMK1111111111111111111111111111111114T1Anm" {} true`
   - Replace `username` and `url` with your information.
   - Copy and paste the command into the CLI_Wallet.
   - Wait for it to broadcast. You will see some yellow words scroll by and then a group of grayish-white text.
3. Close your wallet with `ctrl+d` if open.
4. Shut down whaled with `ctrl+c` (twice).
5. Make a copy of your smoke directory:
   - `cp -r ~/tackle/wls ~/wlsbackup`
   - This is for redundancy in case we need it.
6. Remove the Tackle container
   - `docker rm Tackle`
8. `docker pull jrswab/tackle`
8. `./run.sh`
11. `./whaled.sh`
12. `ctrl+b 1` to open the wallet window.
14. `./wallet.sh`
15. Unlock the wallet with your secret passphrase.
16. Re-enable your witness.
17. Re-lock your wallet (it seems whaled will run fine even if the wallet is locked and it's safer)

## Updating an RPC and Seed node coming soon.