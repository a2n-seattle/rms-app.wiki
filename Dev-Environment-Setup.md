1. Download Git

    a. Download from [website](https://git-scm.com/downloads)

    b. Verify that you downloaded it by running `git --version`

2. Download node and npm

    a. Download from [website](https://www.npmjs.com/get-npm)

    b. Verify that you downloaded it by running `npm --version && node --version`

3. [ONLY IF YOU HAVE A MAC] Install Homebrew, then watchman

    a. From a terminal interface:

        i. `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`

        ii. `brew install watchman`

4. Download VS Code

    a. Download from [website](https://code.visualstudio.com/download)

5. Setup Github

    a. Should have gotten a email invitation to the workspace. (Ping Jeremy if you didn’t get the invite)

    b. Follow the instructions to get access to the code base

6. Setup AWS

    a. Should have gotten a email invitation to your new AWS Account with corresponding temporary password, Access Key ID and Secret Access Key (Ping Jeremy if you didn’t get the invite)

    b. Follow the instructions to change your password

7. Install and Configure the AWS CLI

    a. Follow instructions from [website](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-getting-started.html)

    b. From a Terminal interface, run `aws configure`

        i. Enter the Access Key ID from email

        ii. Enter the Secret Access Key from email

        iii. Enter the Region to be us-west-2

        iv. Ignore the rest of the inputs. Just click enter a bunch of times.

8. Install Amplify CLI and Expo CLI

    a. From a Terminal interface, run `npm install -g @aws-amplify/cli expo-cli`

9. Setup Git Directory

    a. From a terminal interface:

```
cd Documents
git clone https://github.com/a2n-seattle/rms-app.git
cd rms-app
npm install
npm run build
amplify init
npm run test:unit
npm run start
```

b. For amplify init command, you may need to finish up the dialogue as such:

```
? Do you want to use an existing environment? **Yes**
? Choose the environment you would like to use? **alpha**
? Choose your default editor: **Visual Studio Code**
Using default provider awscloudformation
? Select the authentication method you want to use: **AWS access keys**
? accessKeyId: <Access Key Jeremy sent you>
? secretAccessKey: <Secret Jeremy sent you>
? region: **us-west-2**
```

_Make sure that this redirects you to a webpage correctly._

11. Install the Expo Go app on your phone, to allow you to test the application on your phone.

12. Open ~/Documents/rms-app directory in VS Code
