<p align="center">
  <a href="https://globecyber.com"><img src="https://raw.githubusercontent.com/globecyber/Infornito/master/repo/infornito.png" ><br></a>
  <img src="https://img.shields.io/badge/Platform-Windows%20%7C%20MacOS%20%7C%20Linux-brightgreen.svg">
  <a href="https://www.python.org/downloads/">
  <img src="https://img.shields.io/badge/Python-3.*-blue.svg"></a>
  <a href="https://github.com/globecyber/Infornito/blob/master/LICENSE">
  <img src="https://img.shields.io/github/license/GlobeCyber/Infornito.svg"></a>
  <a href="https://github.com/globecyber/Infornito/releases"><img src="https://img.shields.io/github/release-pre/GlobeCyber/Infornito.svg"></a>
  <a href="https://github.com/globecyber/Infornito/issues">
  <img src="https://img.shields.io/github/issues-raw/GlobeCyber/Infornito.svg"></a>
</p>

# Infornito 
Infornito developed in Python 3.x and has as purpose extract all forensic interesting information of Chrome, Firefox, Safari browsers to be analyzed. Due to its Python 3.x developement, might not work properly in old Python versions, mainly with certain characters. Works under Unix and Windows 32/64 bits systems. Works in command line interface, so information dumps could be redirected by pipes with tools such as grep, awk, cut, sed... Infornito allows to visualize following sections, search customization and extract certain content.

## Table of Contents

- [Installation](#installation)
	- [Requirements](#requirements)
- [Usage](#usage)
  - [Profiles](https://github.com/globecyber/Infornito/wiki/Profiles)
  - [History](https://github.com/globecyber/Infornito/wiki/History)
  - [Downloads](https://github.com/globecyber/Infornito/wiki/Downloads)
  - [Fingerprint](https://github.com/globecyber/Infornito/wiki/Fingerprint)
  - [Export](https://github.com/globecyber/Infornito/wiki/Export)

## Installation
```bash
git clone https://github.com/GlobeCyber/Infornito
```
### Requirements
- [Python 3](https://www.python.org/downloads/)

## Usage
```
  _______     __       _____     __
 / ___/ /__  / /  ___ / ___/_ __/ /  ___ ____
/ (_ / / _ \/ _ \/ -_) /__/ // / _ \/ -_) __/
\___/_/\___/_.__/\__/\___/\_, /_.__/\__/_/
                         /___/
            < Infornito v1.1 >

usage: infornito.py [-h] {profiles,history,downloads,fingerprint} ...

Browser forensic tool

positional arguments:
  {profiles,history,downloads,fingerprint}

optional arguments:
  -h, --help            show this help message and exit
```