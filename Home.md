# Welcome to the Omnipede Wiki!
Here you kind find all sorts of things related to Omnipede.
- [How to use](#How-to-use)
     - [Basic use](#Basic-use)
     - [Config](#Config)
- [Things that don't work yet](#Things-that-dont-work-yet)
- [Changelog](#Changelog)
- [Plans](#Plans)
## How to use
Here you kind find all sorts of things related to using Omnipede.
- [Basic use](#Basic-use)
- [Config](#Config)
### Basic use
1. Press the "Copy Game" button in the pause menu
2. Paste the game into omnipede-input.json
3. Run omnipede.exe
```
Config Loaded:
     Depth: 2
     File Path: .\omnipede-input.json
Position Decoded
Starting Search For "Best" Move
Move Found:
     Position Value: 0
     Add: {"xCoord":4,"yCoord":5,"type":"pawnsW","hasMoved":true}
     Remove: {"xCoord":4,"yCoord":5,"type":"pawnsB","hasMoved":true}
     Remove: {"xCoord":5,"yCoord":4,"type":"pawnsW","hasMoved":true}
Total Run Time: 00:00:00.7679507
```
4. Find `Add:` and `Remove:` in the output
    1. `Add:` has the position of where you will move the pice to
    2. One `Remove:` has the position of the piece you want to move
    3. The other `Remove:` has the position of the piece you are capturing
5. Move the piece from the `Remove:` position to the `Add:` position
     1. You can turn on perspective mode and look strat down to acuratly find the positions on the board
     2. Match the text after `"type":` with the `Add:` to know wich `Remove` you should be moving the piece from
     3. In this example it want's you to move the white pawn on (5, 4) to (4, 5), capturing the black pawn on (4, 5)
6. Press any key to close the application
### Config
To edit the config, open omnipede-config.json, the default settings should be:
```
{"depth":"2","lineLength":"1","movesSearchedFrequency":"1000","filePath":".\\omnipede-input.json","errorDetection":"false"}
```
- `depth` controls how many turns deep it searches
     - Default value: 2
     - Value type: any integer bigger then 0
     - Larger values makes the moves better
     - Biggest performance impact
          - `depth = 2` `Total Run Time: 00:00:00.7942125`
          - `depth = 3` `Total Run Time: 00:00:29.7451486`
          - `depth = 4` `Total Run Time: 00:32:50.9531744`
- `lineLength` controls how many times it will play it's self
     - Default value: 2
     - Value type: any integer bigger then 0
     - Large performance impact
          - `lineLength =   1` `Total Run Time: 00:00:00.3535219`
          - `lineLength =   5` `Total Run Time: 00:00:00.7960417`
          - `lineLength =  50` `Total Run Time: 00:00:04.2881493`
          - `lineLength = 500` `Total Run Time: 00:00:34.4056641`
- `movesSearchedFrequency` controls how often it will put `Moves Searched: [int movesSearched]` into the console
     - Default value: 1000
     - Value type: any integer bigger then -2
     - Puts `Moves Searched: [int movesSearched]` into the console when `[int movesSearched]` is divisible by `movesSearchedFrequency`
     - 0 will never put `Moves Searched: [int movesSearched]` into the console, but it will still put the total moves searched into the console
     - -1 will disable the system entirely
     - Medium performance impact
          - `movesSearchedFrequency =   -1` `Total Run Time: 00:00:00.7769096`
          - `movesSearchedFrequency =    0` `Total Run Time: 00:00:00.8263231`
          - `movesSearchedFrequency = 1000` `Total Run Time: 00:00:00.8418260`
          - `movesSearchedFrequency =  100` `Total Run Time: 00:00:00.8320803`
          - `movesSearchedFrequency =   10` `Total Run Time: 00:00:02.1836540`
          - `movesSearchedFrequency =    1` `Total Run Time: 00:00:05.1798149`
- `filePath` controls  the file path for the input 
     - Default value: .\\omnipede-input.json
     - Value type: the file path to a json file congaing a valid game state.
- `errorDetection` controls whether the program checks for an _**extremely**_ bad error that probably won't happen in the current version
     - Default value: true
     - Value type: boolean (true or false)
     - Having this value be false makes the program much faster
     - I recommend making the value true if you mess around with the source code
     - Medium performance impact
          - `errorDetection = false` `Total Run Time: 00:00:00.7833702`
          - `errorDetection =  true` `Total Run Time: 00:00:01.2679155`
## Things that don't work yet
These things only apply to the moves it thinks can be made so if the game pasted in has pawn promotion it **_should_** know what happened
- It doesn't know that pawns can promote
- It assumes that it is always playing Limit 7
- It might not always obey check rules, but I think as long as depth >=2 it should work
## Changelog
### V0.1.2
- Added Lines, you can now make the engine play it's self automaticly
     - Added `lineLength` config option
- Added `movesSearchedFrequency` config option
- Refactored config system
### V0.1.1
- Fixed a bug that caused a crash when loading some games
- Added `errorDetection` to the config
- Added `Moves Searched` when running the program
### V0.1.0
- First version
## Plans
- Refactor code, this is all  internal and shouldn't effect the behavior too much
     - Json decoder
     - Move lister (make it list possible turn instead of possible positions for better performance)
     - Engine (make it work with the new move lister)
- Make things work
     - make it know that it can promote pawns
     - make it know how to play infinite movement games