**Base localization package** - extracted original game files from `Data.p4k` package which can be used as base version for your localization.
All your localization work should be done based on latest version of this base package.

After each game update you should check for latest version of base package and get list of changed files since latest base package used by your localization to re-apply changes on latest version. In case base package is missing please request it by create new issue on GitHub  

Please note we support only LIVE versions for now (no PTU or evocati)

### Install base package in modding environment
1. Copy new base package files which was modified by CIG to your modding environment.  
Content of `/data/Localization/english/` folder should be put inside your localization folder `/data/Localization/<language>/`,  
where `<language>` is language name which you decide take for localization (same as value of `g_language`)
2. Apply all changes to base package files

### Update base package in modding environment
1. Clean modding environment from previous base package files (to reduce scope of work remove only changed files from last base package your are used)
2. Copy new base package files which was modified by CIG to your modding environment.  
Content of `/data/Localization/english/` folder should be put inside your localization folder `/data/Localization/<language>/`,  
where `<language>` is language name which you decide take for localization (same as value of `g_language`)
3. Apply all changes to modified base package files

### Available base localization package versions

#### LIVE

**LATEST** - [3.17.0 LIVE](https://github.com/defterai/StarCitizenModding/tree/original/3_17_0) [[diff from 3.16.1](https://github.com/defterai/StarCitizenModding/compare/original/3_16_1...original/3_17_0)]  

**PREVIOUS**:
[3.14.1 LIVE](https://github.com/defterai/StarCitizenModding/tree/original/3_14_1) [[diff from 3.13.1](https://github.com/defterai/StarCitizenModding/compare/original/3_13_1...original/3_14_1)]  
[3.13.1 PTU](https://github.com/defterai/StarCitizenModding/tree/original/3_13_1) [[diff from 3.13.0](https://github.com/defterai/StarCitizenModding/compare/original/3_13_0...original/3_13_1)]  
[3.13.0 LIVE](https://github.com/defterai/StarCitizenModding/tree/original/3_13_0) [[diff from 3.12.1](https://github.com/defterai/StarCitizenModding/compare/original/3_12_1...original/3_13_0)]  
[3.12.1 LIVE](https://github.com/defterai/StarCitizenModding/tree/original/3_12_1) [[diff from 3.12.0](https://github.com/defterai/StarCitizenModding/compare/original/3_12_0...original/3_12_1)]  
[3.12.0 LIVE](https://github.com/defterai/StarCitizenModding/tree/original/3_12_0) [[diff from 3.11.1](https://github.com/defterai/StarCitizenModding/compare/original/3_11_1...original/3_12_0)]  
[3.11.1 LIVE](https://github.com/defterai/StarCitizenModding/tree/original/3_11_1) [[diff from 3.11.0](https://github.com/defterai/StarCitizenModding/compare/original/3_11_0...original/3_11_1)]  
[3.11.0 LIVE](https://github.com/defterai/StarCitizenModding/tree/original/3_11_0) [[diff from 3.10.2](https://github.com/defterai/StarCitizenModding/compare/original/3_10_2...original/3_11_0)]  
[3.10.2 LIVE](https://github.com/defterai/StarCitizenModding/tree/original/3_10_2) [[diff from 3.10.1](https://github.com/defterai/StarCitizenModding/compare/original/3_10_1...original/3_10_2)]  
[3.10.1 LIVE](https://github.com/defterai/StarCitizenModding/tree/original/3_10_1) [[diff from 3.10.0](https://github.com/defterai/StarCitizenModding/compare/original/3_10_0...original/3_10_1)]  
[3.10.0 LIVE](https://github.com/defterai/StarCitizenModding/tree/original/3_10_0) [[diff from 3.9.1](https://github.com/defterai/StarCitizenModding/compare/original/3_9_1...original/3_10_0)]  
[3.9.1 LIVE](https://github.com/defterai/StarCitizenModding/tree/original/3_9_1)

#### PTU

**LATEST** - [3.14.1 PTU](https://github.com/defterai/StarCitizenModding/tree/original/3_14_1) [[diff from 3.13.1](https://github.com/defterai/StarCitizenModding/compare/original/3_13_1...original/3_14_1)]  