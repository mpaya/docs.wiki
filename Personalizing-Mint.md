#### Adding apps to the panel
Go to Menu, search the app, right click on `Add to panel`

#### Have PDF documents spoken out loud
You can use Okular. Use either software manager or Terminal to install packages. 
* optional, if not installed, a speech dispatcher and language synthesizer. espeak is default to some software.
```
sudo apt-get install -y speech-dispatcher-festival espeak
sudo apt-get install festlex-cmu festlex-poslex

### Download and install a language 
# create and enter directory (requires sudo)
mkdir -p /usr/share/festival/voices/{english,spanish}
cd /usr/share/festival/voices/english/
# download and unpack voice file
sudo wget -c http://www.speech.cs.cmu.edu/cmu_arctic/packed/cmu_us_clb_arctic-0.95-release.tar.bz2
sudo tar jxf cmu_us_clb_arctic-0.95-release.tar.bz2 
# modify name, backup config and add voice
sudo ln -s cmu_us_clb_arctic cmu_us_clb_arctic_clunits
sudo cp /etc/festival.scm /etc/festival.scm.backup
sudo vim /etc/festival.scm
# add `(set! voice_default 'voice_cmu_us_clb_arctic_clunits)` at the end

# test synthesizer
echo "This is a test." | festival --tts
LC_TIME=C date '+%A, %B, %-d, %Y; %H and %M' | espeak

# configure and test speech dispatcher
festival --server &
spd-conf
sudo vim ~/.config/speech-dispatcher/speechd.conf # uncomment AddModule espeak

# cleanup
rm /usr/share/festival/voices/english/cmu_us_clb_arctic-0.95-release.tar.bz2
```
* Install `KMouth` and `Jovie`. 
```bash
sudo apt-get update -y

## required
sudo apt-get install -y jovie
sudo apt-get install -y kmouth
```
* Configure  `KMouth`

* Once they are installed, go to `Tools > Speak` in okular
   * full pages or squares with text can be read