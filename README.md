# Android device tree for samsung SM-X200 (gta8wifi)

```
#
# SPDX-FileCopyrightText: The LineageOS Project
# SPDX-License-Identifier: Apache-2.0
#

How-to compile it:

git clone https://github.com/ismail-demirbas/android_device_samsung_gta8wifi.git device/samsung/gta8wifi

cd device/samsung/gta8wifi

cp -r ../../../tools/extract-utils ../../../tools/extract-utils2

rm -rf ../../../tools/extract-utils

cp -r extract-utils ../../../tools/

.extract-files.py "directory where vendor is located"

make your changes and compile

```
