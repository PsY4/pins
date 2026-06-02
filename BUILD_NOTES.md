# PI-NINA — Notes de build (fork PINS pour AstroBerry / Pi 5)

Build perso `3.3.0.1046` faisant fonctionner les **caméras ZWO réelles + le pipeline d'imagerie** sur Raspberry Pi 5 (arm64, Debian trixie). Deux pièces natives manquaient au packaging PINS d'origine.

## 1. Build managé (cross-build depuis x64 ou natif Pi)

SDK **.NET 10**. Libs natives arm64 (`NINA/External/`) : récupérées via le bundle PINS
(`http://cloud.astro-narren.de/...`, souvent indisponible → fallback : rsync depuis un
`/home/pi/pins/External` existant).

```bash
dotnet restore NINA/NINA.csproj -r linux-arm64
dotnet restore System.Windows.Compat/System.Windows.Compat.csproj
dotnet build System.Windows.Compat/System.Windows.Compat.csproj -c Release --no-restore
dotnet build NINA/NINA.csproj -c Release -r linux-arm64 --no-restore
dotnet publish NINA/NINA.csproj -c Release -r linux-arm64 --no-build -o publish/linux-arm64
cp System.Windows.Compat/bin/Release/net10.0/System.Windows.dll publish/linux-arm64/System.Windows.dll
# s'assurer que publish/linux-arm64/External existe (sinon copier NINA/External)
```

## 2. Caméra ZWO (libASICamera2)

`NINA.Equipment/SDK/CameraSDKs/ASISDK/ASICameraDll.cs` charge `External/linux-arm64/ASI/libASICamera2.so`
(via `DllLoader`). Cette lib **n'était pas packagée**. La copier dans le bundle/publish :

```bash
cp /usr/lib/aarch64-linux-gnu/libASICamera2.so  NINA/External/linux-arm64/ASI/libASICamera2.so
# (fournie par le paquet Debian `libasi`)
```
→ l'ASI220MM Mini s'énumère (`Id=ZWOptical_ZWO ASI220MM Mini_`), se connecte, capture.

## 3. Pipeline image (OpenCvSharpExtern)

Le shim `System.Windows.Compat` route `System.Drawing.Bitmap` vers **OpenCvSharp**, qui exige
`libOpenCvSharpExtern.so`. Aucun runtime arm64 officiel/compatible trixie (les NuGet `*.runtime.linux-arm64`
dépendent de FFmpeg 6 / tesseract absents). → **compiler contre l'OpenCV 4.10 système** :

```bash
sudo apt-get install -y cmake build-essential libopencv-dev
git clone --depth 1 --branch 4.11.0.20250507 https://github.com/shimat/opencvsharp ~/opencvsharp
cd ~/opencvsharp/src/OpenCvSharpExtern
# xfeatures2d (non-free) absent de Debian → le retirer :
sed -i 's|#include <opencv2/xfeatures2d.hpp>|//&|' include_opencv.h
echo '// emptied' > xfeatures2d.cpp
cd ~/opencvsharp/src && mkdir -p build && cd build
cmake -DCMAKE_BUILD_TYPE=Release .. && make -j4
cp OpenCvSharpExtern/libOpenCvSharpExtern.so /home/pi/pins/libOpenCvSharpExtern.so   # au root de l'app
```
→ `capture?getResult=true&stretch=true` renvoie l'image (`Response:{Image:"<base64 PNG>"}`).

## 4. Déploiement sur le Pi

```bash
sudo systemctl stop pins.service
rsync -az publish/linux-arm64/ astroberry@PI:/home/pi/pins/     # SANS --delete (garde les plugins de ~/.local/share/NINA/Plugins)
sudo systemctl restart pins.service
```

## TODO reproductibilité
- Intégrer `libASICamera2.so` + `libOpenCvSharpExtern.so` au packaging (Debian `.deb`) automatiquement.
- **Focuser Gemini (myfocuserpro2)** : `NINA.INDI` n'énumère pas le driver série configuré dans le profil
  (`INDIClient.GetDevices` / démarrage FIFO) → à corriger.
