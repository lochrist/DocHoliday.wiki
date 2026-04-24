# How to setup a new machine

## Configure Windows on a new Computer
See [this](https://confluence.unity3d.com/display/ITKB/Windows+New+Devices).

## Setup VPN to work from home
- Install [GlobalProtect](https://helpdesk.unity3d.com/support/solutions/articles/19000103969-Set-up-and-use-GlobalProtect-VPN-on-Windows)

## Install Slack
- [Slack](unity3d.slack.com)

## Git
- Latest git. **DO NOT USE THE MTTY GIT BASH, USE THE WINDOW CMD GIT BASH!!!!!!**

## Perl
- Install [StrawberryPerl](https://strawberryperl.com/)
- Go into `c:/Program Files/Git/usr/bin` and rename perl.exe to something else. This ensures git bash will use the Strawberry Perl version of git.
- Open Git bash, type: `which perl`

Alternatively you can edit your `.bash_profile` file and ensure Strawberry Perl is the FIRST perl:
`PATH=/c/Strawberry/perl/bin:/c/Strawberry/perl/vendor/:$PATH`

## Install Visual Studio
- Download Visual Studio Pro
- Ensure to have : C++, C# and Unity Tools installed.
- Go to https://visualstudio.microsoft.com/
- Ensure you can log with your Okta identifier.
- Enter Okta identifier in Licensing windoe of Visual Studio

Extensions for Visual Studio:
- Resharper
- Github copilot (Visual Studio will ask to log onto github. It must be github enterprise of Unity)

## Resharper
- Licensing server is: https://unity.jetbrains-ide-services.com/

## Install Entrian
- License is in 1Password

## Beyond Compare
- License is in 1Password

## Visual Assist
- License is in 1Password

## Create a Work folder
`c:/UnitySrc`

If you are on Windows and use Crowdstrike, you have to use a root folder called `UnitySrc` to prevent the Virus scanner from slowing the build process down too much. In addition to the name of the folder, you have to set a special registry key. See: [Crowdstrike Dev setup](https://confluence.unity3d.com/pages/viewpage.action?spaceKey=ITKB&title=CrowdStrike+Developer+Settings)

## Get a Unity License 
1. Check doc for [license setup](https://confluence.unity3d.com/display/GP/Creating+Internal+Developer+License+from+Genesis+Admin+Portal+-+Unity+Pro)
    Or check [Genesis licensing](https://genesis.hq.unity3d.com/ticket/internal-serials) directly.
2. Go to the portal. If access is denied, send an email to InternalAccessRequest@unity3d.com
3. Then you should get a code similar to .
4. Install the latest unity binary version (from the official installer)
5. Add the license code to an existing account or create a new one.

## Install Unity from the Hub (necessary for compilation)
Install a version of Unity from the Hub if you don't already have one. It is imperative that you have an already installed version of Unity so that DLL required by Unity are properly installed. Otherwise you might end up having errors while building the editor resources because Unity won't be able to launch properly.

## SSH Setup for Github
Create [SSH key](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account) and upload it to github.

## Clone Unity repo
- Go to [Unity github](https://github.cds.internal.unity3d.com/unity/unity).
- Clone repo
`git clone git@github.cds.internal.unity3d.com:unity/unity.git gunity1`

## Compile Unity and tests it!
See [Unity Developer KB](Unity-Developer-KB) for more information on compilation.

## Pray the IT Gods
Do it.