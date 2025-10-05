Prerequisites:
* [Python 3.11](https://www.python.org/downloads/release/python-3111/) or later
* [Pip](https://pypi.org/project/pip/)


<details>
<summary>Windows</summary>

* [Download Microsoft Visual C++](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist)
* [Download FFmpeg](https://www.ffmpeg.org/download.html)
* Open Powershell:
   ```
   cd $HOME
   ```
   ```
   Invoke-WebRequest -Uri "https://github.com/Ethorbit/SoundPrompt/releases/download/v0.1.4/soundprompt-0.1.4-py3-none-any.whl" -OutFile "soundprompt-0.1.4-py3-none-any.whl"
   ```
   ```
   pip install --user soundprompt-0.1.4-py3-none-any.whl
   ```
   ```
   python -m site --user-base
   ```
That last Powershell command will print something like:
   > C:\Users\YourName\AppData\Roaming\Python\Python311

   Your scripts are in:
   > C:\Users\YourName\AppData\Roaming\Python\Python311\Scripts

   Add this folder to your PATH permanently:

   * Open Start → Edit the system environment variables → Environment Variables

   * Under User variables, select Path → Edit → New

   * Paste the Scripts folder path

   * Click OK to save

   Re-open Powershell:

   ```
   soundprompt
   ```
</details>

<details>
<summary>macOS</summary>

These steps might be incorrect as I do not have macOS install to test currently:

* Install: [Homebrew](https://brew.sh/)
* In the terminal, run:
   ```
   cd $HOME
   ```
   ```
   brew update
   ```
   ```
   brew install ffmpeg portaudio wget
   ```
   ```
   wget https://github.com/Ethorbit/SoundPrompt/releases/download/v0.1.4/soundprompt-0.1.4-py3-none-any.whl
   ```
   ```
   pip3 install ./*.whl
   ```
   ```
   soundprompt
   ```


</details>

<details>
  <summary>Linux</summary>

 <details>
    <summary>Manually (Debian Trixie)</summary>

  In a terminal, run:

```
cd $HOME
```
```
apt-get update
```
 
```
apt-get install -y ffmpeg libportaudio2 wget
```

```
wget https://github.com/Ethorbit/SoundPrompt/releases/download/v0.1.4/soundprompt-0.1.4-py3-none-any.whl
```

```
pip install --user ./*.whl
```

```
soundprompt
```
  </details>

  <details>
    <summary>With Docker</summary>

  Your host must be running the following:
  * PulseAudio
  * X11 Desktop

  At the root of the project, run:

  ```
  xhost +SI:localuser:${USER}
  ```
  ```
  docker compose --profile app run app --load /my/library
  ```
  </details>
</details>
