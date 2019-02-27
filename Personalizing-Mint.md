#### Adding apps to the panel
Go to Menu, search the app, right click on `Add to panel`

#### Have PDF documents spoken out loud
You can use Okular. Use either software manager or Terminal to install packages. 
* Install `KMouth` and `Jovie`. 
```bash
sudo apt-get update -y

## required
sudo apt-get install -y jovie
sudo apt-get install -y kmouth

## optional
sudo apt-get install -y speech-dispatcher-festival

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
sudo echo "(set! voice_default 'voice_cmu_us_clb_arctic_clunits)" >> /etc/festival.scm

# test it
echo "This is a test." | festival --tts

# cleanup
rm /usr/share/festival/voices/english/cmu_us_clb_arctic-0.95-release.tar.bz2
```
* Configure `jovie` first and then `KMouth`
* Once they are installed, go to `Tools > Speak` in okular
   * full pages or squares with text can be read