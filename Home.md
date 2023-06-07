### Maltego Transform Partner to Ghunt 

[![forthebadge made-with-python](http://ForTheBadge.com/images/badges/made-with-python.svg)](https://www.python.org/)

## 💎 About 

Per their Github page, "[Ghunt (v2)](https://github.com/mxrch/GHunt) is an offensive Google framework, designed to evolve efficiently.
It's currently focused on OSINT, but any use related with Google is possible." Ghunt-Maltego utilizes the Ghunt python library to create Transforms in Maltego.

Please use this tool ethically by respecting people's privacy and only collecting intelligence where explicit permission has been granted or otherwise legally qualified to do so. We are not responsible for any illegal use.

## 🎚️ Version
Ghunt-Maltego releases will be versioned using dotted triples, similar to [Semantic Version](http://semver.org/). For this specific document, we will refer to the respective components of this triple as <major>.<minor>.<patch>. The version number may have additional information, such as "-alpha.1", "-beta.2" to mark alpha and beta versions for earlier access. Such releases will be considered as "pre-releases".

| Version                          | Supported          | Release Date |
|----------------------------------|--------------------|--------------|
| Ghunt-Maltego 1.0.x              | ✅                | TBD          |
| 🕰️ Ghunt-Maltego 1.0.0-beta      | ✅                | 2 June 2023  |

🕰️ *Current version*

Looking for our [Security Policy](https://github.com/kodamaChameleon/ghunt-maltego/security/policy)?

## 🛠️ Setup
### Requirements
The following versions reflect the *known working* condition in which the project was developed and does not necessarily indicate a minimum standard.
- Maltego 4.3.0
- Python 3.11.2
   - maltego-trx 1.6.0
   - ghunt 2.0.3
   - geocoder 1.38.1
 - A Gmail Account
 - Ghunt Firefox/Google Companion (Optional)
   
### Installation
```
   cd ~/.local/bin
   git clone https://github.com/kodamaChameleon/ghunt-maltego.git
   cd ghunt-maltego
   python3 setup.py
```
Explanation:
1) Navigate to the default installation location for python packages (assumes Linux distribution)
2) Clone the git repository to your local workspace
3) Navigate to the ghunt-maltego directory
4) Launch the setup.py configuration script  
   a) Installs python dependencies (ghunt will be installed using pip to be used as a library)  
   b) Obtain google account login credentials  
   
<img src="https://github.com/kodamaChameleon/ghunt-maltego/blob/main/img/ghunt_login.png">

At this point you have a couple of options for adding your credentials to ghunt. Perhaps the simplest method is to used the Ghunt Firefox or Google companion extension.
   
The extension is available on the following stores :\
\
[![Firefox](https://files.catbox.moe/5g2ld5.png)](https://addons.mozilla.org/en-US/firefox/addon/ghunt-companion/)&nbsp;&nbsp;&nbsp;[![Chrome](https://storage.googleapis.com/web-dev-uploads/image/WlD8wC6g8khYWPJUsQceQkhXSlv1/UV4C4ybeBTsZt43U4xis.png)](https://chrome.google.com/webstore/detail/ghunt-companion/dpdcofblfbmmnikcbmmiakkclocadjab)
   
**Warning:** 🚨🚨🚨 It is fundamentally dangerous to provide your credentials to unfamiliar applications. Best practice here would be to create a separate gmail account used solely for the purpose of ghunt.

### Local Transforms
1) In Maltego, select the Transforms tab and click *New Local Transform*  

<p><img src="https://github.com/kodamaChameleon/ghunt-maltego/blob/main/img/ghuntFromEmail_config.PNG"></p> 
<p><img src="https://github.com/kodamaChameleon/ghunt-maltego/blob/main/img/ghuntFromEmail_cmd.PNG"></p>  
   
 2) Repeat the same process for the second transform  
   
 <p><img src="https://github.com/kodamaChameleon/ghunt-maltego/blob/main/img/ghuntToReviews_config.PNG"></p>
 <p><img src="https://github.com/kodamaChameleon/ghunt-maltego/blob/main/img/ghuntToReviews_cmd.PNG"></p> 
   
 3) If you want to combine the two transforms into an automated process, select the Machines tab and click *New Machine*  
   
 <img src="https://github.com/kodamaChameleon/ghunt-maltego/blob/main/img/ghuntMachine_config.PNG" style="text-align: center;"> 
   
 4) In the *Machine Editor* window, copy and paste the contents from [ghunt.msl](https://github.com/kodamaChameleon/ghunt-maltego/tree/main/machines/ghunt.msl)  
   
### Demo

<img src="https://github.com/kodamaChameleon/ghunt-maltego/blob/main/img/ghunt.gif"> 

## 🧙 Features
The following is a list of supported Ghunt data types.
   
| Data Type       | Supported  |Entity             |
|-----------------|------------|-------------------| 
| Full Name       | ✅         | maltego.Person    |
| Profile Photos  | ✅         | maltego.Image     |
| Cover Photos    | ❌         |                   |
| User Type       | ❌         |                   |
| Gaia ID         | ❌         |                   |
| Enabled Apps    | ✅         |maltego.Service    |
| Review Company  | ✅         |maltego.Company    |
| Review Rating   | ✅         |maltego.Sentiment  |
| Review Type     | ✅         |maltego.Industry   |
| Review Tag      | ✅         |maltego.hashtag    |
| Review Location | ✅         |maltego.Location   |
| Review Photos   | ❌         |                   |
   
*If a Ghunt feature isn't listed here, then it's probably not currently supported by ghunt-maltego. If you would like to see it added, create a feature-enhancement request in GitHub explaining the feature desired and why it would be beneficial to the overall application.*

## 🖥️ Developer Notes
A spot for insight into the developer's 🧠.  
- The geolocation accuracy of the ghuntToReviews could be improved through such tools as Google's API; however, we stuck with utilizing the geocoder package in order to keep the application totally free  
- Cover Photos, while easy to implement, seemed mostly to be the default google cover in our (admittedly) small sampling size  
- Review comments are left as a dynamic property of the maltego.Company entity

## 📜 License
![image](https://img.shields.io/badge/License-GNU%20GPL-blue)

[GNU General Public License v3.0](https://www.gnu.org/licenses/gpl-3.0.fr.html)