I'll be making a new walk through video with these updates as soon as development is complete with the new features. If at anytime while using this guide, these instructions are unclear or you get stuck please message me on Discord.
1. Login to your new server; the host should provide you with root access details.
2. [Download the latest release of setup.sh](https://github.com/jrswab/tackle/releases)
   - `wget https://github.com/jrswab/tackle/releases/download/v1.0.0/setup.sh`
   - Change `v1.0.0` to the most recent version as listed on the releases page.
3. Run the script `sh setup.sh`
4. Once completed; logout and log in as the new user you created during the setup.
5. Open the tackle directory: `cd tackle`
6. `sh run.sh`
7. You will be asked `What do you wish to run?`
  - Type `witness` (lowercase)
8. Press `ctrl+b` then `1` to access the wallet window.
9. `./wallet.sh`
10. `set_password *PickPassphrase*`
11. `unlock <password set with set_password>`
12. `import_key *Your Whaleshares Private Active Key*`
13. `suggest_brain_key`
    - This will give you three keys. A private brain key (all words), a private WIF, and a Public WIF in that order from top to bottom.
    - Save these in a safe place. If you can I recommend encrypting them.
14. `import_key *Private WIF*`
    - Use the private WIF from the suggested brain key command above.
15. `ctrl+b` `0` to go back to the previous Tmux window
16. `./config.sh`
    - Vim is also included in the Docker if you prefer that editor. Use `./config.sh vim`
17. Find the line that says `#witness =`
    - remove the `#` and add your Whaleshares username
    - eg. witness = "jrswab"
    - _Quotes are required._
18. Find the line that says `#private-key =`
    - remove the # and add your private WIF we got from the wallet in step 10.
    - eg. `private-key = xxxxxxxxxxxxxxxx`
    - _No quotes around the key._
19. Save and exit the config
    - In nano: ctrl + x then y to save the press enter to execute.
20. Run `./whaled.sh`
    - Now the witness is running. Wait until you see `handled block ] Got 1 transactions on block` showing on the screen. Once you see them you can now enable your witness.
21. `ctrl+b` then `1` to go back to the screen with your wallet.
22. `update_witness "username" "url" "Public Key" {} true`
    - Replace username and url with your information.
    - The "Public Key" is the public key we got from the wallet in step 10.
    - Copy and paste the command into the CLI_Wallet.
    - Wait for it to broadcast. You will see some yellow words scroll by and then a group of grayish-white text.

Now you can go back to the feed with `ctrl+b` then `0` to see the blocks!
Congrats! You are a witness now!