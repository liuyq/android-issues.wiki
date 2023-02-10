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
     # run checkpatch.pl to check the commit message to avoid any errors/warnings
     $ ./scripts/checkpatch.pl 0001-thermal-drivers-hisi-Drop-second-sensor-hi3660.patch 
     total: 0 errors, 0 warnings, 10 lines checked

     0001-thermal-drivers-hisi-Drop-second-sensor-hi3660.patch has no obvious style problems and is ready for submission.
     $

     # run get_maintainer.pl to get the maintainer list
     $ ./scripts/get_maintainer.pl 0001-thermal-drivers-hisi-Drop-second-sensor-hi3660.patch 
     "Rafael J. Wysocki" <rafael@kernel.org> (supporter:THERMAL)
     Daniel Lezcano <daniel.lezcano@linaro.org> (supporter:THERMAL,blamed_fixes:1/1=100%)
     Amit Kucheria <amitk@kernel.org> (reviewer:THERMAL)
     Zhang Rui <rui.zhang@intel.com> (reviewer:THERMAL)
     Eduardo Valentin <edubezval@gmail.com> (blamed_fixes:1/1=100%)
     linux-pm@vger.kernel.org (open list:THERMAL)
     linux-kernel@vger.kernel.org (open list)
     $

     # send out the patches to the mailing list for review
     $ git send-email \
                --suppress-cc=all \   # suppress all auto cc values, which found from the patch automatically
                --to=yongqin@linaro.org \ # in format of <address>,…​  check [MAINTAINERS](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/MAINTAINERS) to see whom should be sent to
                --cc=yongqin.liu@linaro.org \ # related person
                tested-by/ \ # patches directory or a patchset file
                --in-reply-to=CAMSo37WW9veYH6=tHqUR2pa_7YX1UuzHqLBHit60P2QyzQmCEw@mail.gmail.com \ # not sure if it's correct
                --thread \ 
                --no-chain-reply-to   
     ```
     description about the --in-reply-to option, not sure how to find the message-id yet
     ```
     --in-reply-to=<identifier>
        Make the first mail (or all the mails with --no-thread) appear as a reply to the given Message-Id,
        which avoids breaking threads to provide a new patch series. The second and subsequent
        emails will be sent as replies according to the --[no-]chain-reply-to setting.

        So for example when --thread and --no-chain-reply-to are specified, the second and subsequent patches
        will be replies to the first one like in the illustration below where [PATCH v2 0/3]
        is in reply to [PATCH 0/2]:

            [PATCH 0/2] Here is what I did...
              [PATCH 1/2] Clean up and tests
              [PATCH 2/2] Implementation
              [PATCH v2 0/3] Here is a reroll
                [PATCH v2 1/3] Clean up
                [PATCH v2 2/3] New tests
                [PATCH v2 3/3] Implementation

        Only necessary if --compose is also set. If --compose is not set, this will be prompted for.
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
