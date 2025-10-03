Prerequisites:
* [Python 3.11](https://www.python.org/downloads/)
* [Pip](https://pypi.org/project/pip/)


<details>
<summary>Windows</summary>

Unfinished

</details>

<details>
<summary>macOS</summary>

* Install: [Homebrew](https://brew.sh/)
* In the terminal, run:
   ```
   brew update
   ```
   ```
   brew install ffmpeg portaudio wget
   ```
   ```
   wget https://github.com/Ethorbit/SoundPrompt/releases/download/v0.1.0/soundprompt-0.1.0-py3-none-any.whl
   ```
   ```
   pip3 install --user soundprompt-0.1.0-py3-none-any.whl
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
apt-get update
```
 
```
apt-get install -y ffmpeg libportaudio2 wget
```

```
wget https://github.com/Ethorbit/SoundPrompt/releases/download/v0.1.0/soundprompt-0.1.0-py3-none-any.whl
```

```
pip install --user soundprompt-0.1.0-py3-none-any.whl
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
