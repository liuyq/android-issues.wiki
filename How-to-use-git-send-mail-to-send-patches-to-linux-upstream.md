1. some links to read first
   - [how to create patches, write commit message](https://www.kernel.org/doc/html/latest/process/5.Posting.html?highlight=stable)
   - [another link about how to create patches, write commit message, with more details](https://www.kernel.org/doc/html/latest/process/submitting-patches.html#submittingpatches)
   - [Everything you ever wanted to know about Linux -stable releases](https://www.kernel.org/doc/html/latest/process/stable-kernel-rules.html#everything-you-ever-wanted-to-know-about-linux-stable-releases)
   - [Linux kernel coding style](https://www.kernel.org/doc/html/latest/process/coding-style.html#linux-kernel-coding-style)
   - [Configure Git](https://www.kernel.org/doc/html/latest/maintainer/configure-git.html#configure-git)
   - [git-send-email](https://git-scm.com/docs/git-send-email)
2. setup git send-email
   refer to the link [here](https://stackoverflow.com/questions/68238912/how-to-configure-and-use-git-send-email-to-work-with-gmail-to-email-patches-to):
   - install send-email
     ```sh
     $ sudo apt update
     $ sudo apt install git-email
     $ git send-email --help
     ```
   - set up ~/.gitconfig
     ```
     [sendemail]
         smtpServer = smtp.gmail.com
         smtpServerPort = 587
         smtpEncryption = tls
         smtpUser = my_email@linaro.org
         # (Optional: we'll leave this commented out and use a different way)
         # smtpPass = PASSWORD
     [credential]
         helper = store
     ```
   - generate the application specific password

     https://security.google.com/settings/security/apppasswords
   - run git send-email for check
     ```sh
     $ git send-email --suppress-cc=all --to=yongqin@linaro.org --cc=yongqin.liu@linaro.org tested-by/ --in-reply-to=CAMSo37WW9veYH6=tHqUR2pa_7YX1UuzHqLBHit60P2QyzQmCEw@mail.gmail.com --thread --no-chain-reply-to
     ```
3. use git format-patch to generate the patches
   ```sh
   $ git format-patch --cover-letter -o outgoing/
   $ edit outgoing/0000-*
   $ git send-email outgoing/*
   ```
   more examples on [git send-email](https://www.freedesktop.org/wiki/Software/PulseAudio/HowToUseGitSendEmail/)

4. tip & tricks
   - make sure to do the cherry-picks on the [upstream stable kernel](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git)
     
     instead of the vendor kernel, as the vendor kernel might have some changes not been upstreamed yet
   - how to send the patches in one thread & how to send the patches as reply to one existing thread?

     "--thread" and "--no-chain-reply-to" are supposed to do that, but need to check
