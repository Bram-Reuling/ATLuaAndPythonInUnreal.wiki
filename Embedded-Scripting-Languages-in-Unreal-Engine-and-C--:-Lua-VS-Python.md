<h1 align="center">Lua VS Python</h1>

## Brief Description
This wiki will talk about the embedding of scripting languages in Unreal Engine and we will compare the performance of two embedded languages: Lua and Python. The comparisons made in this document focus on the impact on FPS in a game scene and the execution times of the calls being made to the scripting languages from C++ and also from the scripting languages to C++.

Programming language embedding can be described as a process where a host language (in this case C++ or any other compiled language) will run another language (interpreted languages are the most common for this). For example: Unreal Engine uses Python to do editor scripting. Unreal Engine has embedded Python in C++ and exposes functions from C++ to Python but also requires the Python script that will be executed to implement a set of function which the engine can call.

This prototype uses C++ as its host language and Python and Lua as the embedded scripting languages. The prototype also includes a framework for writing game tests and running those tests automatically and retrieving the results from those tests.

**Evaluation Proposal:** Embed Lua and Python in Unreal Engine with C++ and compare the performance on tasks such as writing values to variables and moving game objects around through script and compare the difficulty of embedding and using the scripting languages.

**Relevance:**
Games also leverage the use of embedding languages into them which allows players to extend the games functionality by creating mods or addons. A good example of a game that uses an embedded scripting language is Garry's Mod which uses the language Lua (Pearson, Craig (29 August 2012). Furthermore, scripting languages are also used in game engines to make the development of games easier for for example designer that need to prototype functionality quickly. One of these engines is the engine for Quake that uses QuakeC which is an byte-compiled scripting language that can change behavior of objects during simulation (Lewis & Jacobson, 2002). Another game engine that uses a scripting language is the Unity Game Engine. Unity uses C# to create the logic for game objects and other logic for the games you build in that engine (Singh & Kaur, 2022).

**References:**
* Pearson, Craig (29 August 2012). ["A Brief History Of Garry's Mod: Count To Ten"](https://www.rockpapershotgun.com/2012/08/29/a-brief-history-of-garrys-mod-count-to-ten/). [Rock Paper Shotgun](https://en.wikipedia.org/wiki/Rock_Paper_Shotgun). [Archived](https://web.archive.org/web/20190727103421/https://www.rockpapershotgun.com/2012/08/29/a-brief-history-of-garrys-mod-count-to-ten/) from the original on 27 July 2019. Retrieved 23 April 2023.
* Lewis, & Jacobson. (2002, January). Game Engines in Scientific Research. Retrieved April 24, 2023, from https://www.cse.unr.edu/~sushil/class/gas/papers/GameAIp27-lewis.pdf
* Singh, & Kaur. (2022). Game Development using Unity Game Engine. Game Development Using Unity Game Engine | IEEE Conference Publication | IEEE Xplore. Retrieved April 24, 2023, from https://ieeexplore.ieee.org/stampPDF/getPDF.jsp?tp=&arnumber=10007155&ref=
* Python Foundation. (2023, April). 1. Embedding Python in Another Application. Embedding Python in Another Application. Retrieved April 24, 2023, from https://docs.python.org/3/extending/embedding.html
* OneLoneCoder. (2019, March 24). Embedding Lua in C++ #1 [Video]. YouTube. Retrieved April 24, 2023, from https://www.youtube.com/watch?v=4l5HdmPoynw

## Comparison
### Writing operations
<img src="https://raw.githubusercontent.com/Bram-Reuling/ATLuaAndPythonInUnreal/main/Measurements/WriteFPS.png" width="600" />
<img src="https://raw.githubusercontent.com/Bram-Reuling/ATLuaAndPythonInUnreal/main/Measurements/WriteTime.png" width="600" />

### Reading operations
<img src="https://raw.githubusercontent.com/Bram-Reuling/ATLuaAndPythonInUnreal/main/Measurements/ReadFPS.png" width="600" />
<img src="https://raw.githubusercontent.com/Bram-Reuling/ATLuaAndPythonInUnreal/main/Measurements/ReadTime.png" width="600" />

### Function Calls
#### Add Function
<img src="https://raw.githubusercontent.com/Bram-Reuling/ATLuaAndPythonInUnreal/main/Measurements/AddFPS.png" width="600" />
<img src="https://raw.githubusercontent.com/Bram-Reuling/ATLuaAndPythonInUnreal/main/Measurements/AddTime.png" width="600" />

#### Move Actor Function
<img src="https://raw.githubusercontent.com/Bram-Reuling/ATLuaAndPythonInUnreal/main/Measurements/MoveActorFPS.png" width="600" />
<img src="https://raw.githubusercontent.com/Bram-Reuling/ATLuaAndPythonInUnreal/main/Measurements/MoveActorTime.png" width="600" />

### Difficulty of embedding
## Conclusion