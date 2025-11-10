1. **Install iSH Shell**<br>Download [iSH Shell](https://apps.apple.com/us/app/ish-shell/id1436902243) from the App Store and open it.
1. **Install Git and OpenSSH**<br>In the terminal, run:
    ```
    apk add git openssh
    ```
1. **Set Git username**
    ```
    git config --global user.name "Your Name"
    ```
1. **Set Git email**
    ```
    git config --global user.email "your_email@example.com"
    ```
1. **Generate a new SSH key**<br>Replace the email with your own:
    ```
    ssh-keygen -t ed25519 -C "your_email@example.com"
    ```
1. **Start the ssh-agent**
    ```
    eval "$(ssh-agent -s)"
    ```
1. **Add your SSH private key to the agent**
    ```
    ssh-add /root/.ssh/id_ed25519
    ```
1. **Copy your public key**<br>Display your public key and copy the output:
    ```
    cat /root/.ssh/id_ed25519.pub
    ```
1. **Add the key to GitHub**<br>Go to [GitHub's "Add new SSH Key" page](https://github.com/settings/ssh/new), give it a title, and paste the public key into the **Key** field.

Done! Your iOS device is now set up to use Git over SSH. You can clone, push, and pull repositories securely right from your iPhone or iPad.
