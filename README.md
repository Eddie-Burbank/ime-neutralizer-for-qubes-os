# IME-Neutralizer-for-Qubes-OS

This is a simple script which disables and neutralizes the IME (Intel Management Engine) on the software level. Created for Qubes OS, but will probably work on most other linux distros too..

------- INSTRUCTIONS -------

1. Download script from here in any AppVM.

2. Copy script to dom0: <br>
   ```bash qvm-run --pass-io <VM_NAME> 'cat /home/user/Downloads/ime_neutralize.sh' > /home/<USERNAME>/ime_neutralize.sh```

4. Make script executable:<br>
   ```bash sudo chmod +x ime_neutralize.sh```

5. Run script with sudo:<br>
   ```bash sudo ./ime_neutralize.sh```

6. Reboot system:<br>
   ```bash sudo reboot```

7. Once back in system, run:<br>
   ```bash lsmod | grep mei<br>```

   Zero output means the neutralization was successful.
