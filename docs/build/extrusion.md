---
id: extrusion
title: Build an Extrusion Machine
sidebar_label: Extrusion
---

<div class="videocontainer">
  <iframe width="800" height="400" src="https://www.youtube.com/embed/p4NoY33-Tfo" frameborder="0" allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
</div>

<style>
:root {
  --highlight: #f29094;
  --hover: #f29094;
}
</style>


<div class="videoChapters">
<div class="videoChaptersMain">

# Build an Extrusion Machine

### What is this machine?

Extrusion is a continuous process where shredded plastic enters the hopper, heated and pressed with a screw through a long barrel. The output is a steady line of plastic, and as this machine runs continuously, if you have enough plastic and a well-streamlined process you could (technically) be recycling 24/7 🎉

> Pro-tip: to increase efficiency and diversity we recommend to [upgrade the extruder](https://www.youtube.com/watch?v=zNGuuSKE1pY) with the compression screw.

</div>
<div class="videoChaptersSidebar">

### Video Chapters

- 00:00 Introduction
- 00:46 Hopper
- 02:22 Barrel
- 04:48 Nozzle
- 07:05 Barrel holder
- 08:44 Framework
- 10:43 Electronics
- 15:03 How it works



</div>
</div>


With the extruder, you fill moulds with a continuous line of melted plastic. That means you can make **beams, bricks, tubes and profiles**, used to build furniture, shelves, benches and even structures. You can also spin the line around a mould to make lamps or bowls, or make filament (challenging, but doable).

The 2.0 on this page is great for smaller moulds and for learning. Want to make big beams for building? Have a look at the [Extrusion Pro](https://community.preciousplastic.com/academy/build/extrusionpro).

When extruded, different colours blend nicely together into a clean, even colour. And since the process is easy to see and understand, it's great for education too.

Need a mould? Find extrusion moulds made by the community on the [Bazar](https://bazar.preciousplastic.com/moulds/extruder-moulds/).

### Which version should I build?

We've improved the extruder over the years, and so has the community. Here's what you'll find:

| | Version | What it is |
|---|---|---|
| 🎬 **From the video** | Extrusion 1.0 | The version explained on this page. Great to understand how an extruder works. [See the project](https://community.preciousplastic.com/library/extruder-10)|
| 💪 **Bigger version** | Extrusion Pro / EXTPRO 1.2 | Stronger machine for bigger production, like beams. [Extrusion Pro](https://community.preciousplastic.com/academy/build/extrusionpro) · [EXTPRO 1.2  library project](https://community.preciousplastic.com/how-to/extpro---12) |
| 🌎 **Community versions** | Different designs | Extruders built by recyclers around the world. [See them below](#community) |

**Don't want to build it yourself?** You can buy an extruder, parts or moulds from machine builders on the [Bazar](https://bazar.preciousplastic.com/machines/extruder/).

# 📓 Technical information

These specs are for the version in the video. For the Extrusion Pro, check [its page](https://community.preciousplastic.com/academy/build/extrusionpro).

📓 Type | Extrusion Machine
--- | ---
💎 Version | 2.0
💰 Price new material in NL | +/- €500 + motor (2019 prices)
💰 Price scrap material in NL | +/- €200 (2019 prices)
⚖️ Weight | 35 kg
📦 Dimensions | 500 x 1020 x 1120 mm
⚙️ Screw size | 26 x 600 mm wood auger
⏱ Max running time | 4H/Day
🔌 Voltage | 380V
⚡️ AMP | 5.8A
♻️ Input Flake Size | Medium, Small
💪 Nominal power | 1.5 kW minimum
🔩 Nominal torque | 109 Nm
🔄 Output speed | 40-140 r/min

<!--
![Extrusion v3](assets/build/extrusionv3.jpg)

# 🌐 3D Model
<iframe width="500" height="500" src="https://b2b.partcommunity.com/community/partcloud/embedded.html?route=embedded-viewer&name=Extrusion+Basic+V2.0&model_id=96651&portal=b2b&noAutoload=true&autoRotate=false&hideMenu=true&topColor=%23FFFFFF&bottomColor=%23ffffff&cameraParams=false&varsettransfer=" frameborder="0" id="EmbeddedView-Iframe-96651" allowfullscreen></iframe>
-->


# 🛠 Required machinery & skills
Build Extrusion  | Machines needed | Skills needed
--- | ---| ---
<img style="margin-left: 0;" src="../assets/build/thumb-extrusion.jpg" width="100"/>  | - Drill press <br> - Welding machine (not specific) <br> - Angle grinder | - Welding (intermediate) <br> - Assembling (intermediate) <br> - Electronics (intermediate)

Don't have the machines or skills? You can find a builder near you on the [map](https://community.preciousplastic.com/map), or buy a ready-made extruder on the [Bazar](https://bazar.preciousplastic.com/machines/extruder/).

# ⚡️ Electronic box
Explanation of the electric components inside this machine. More information and schematics can be found in the download-kit.

* <b>PID Controller:</b> the brains of the machine where you can set your desired temperatures. It will send power to the heaters until PV (point variable) matches the SV (set value). It does this using readings from the thermocouple and the SSR.
*  <b>SSR:</b> the Solid State Relay is an electronic ‘switch’ that opens and closes depending on the signal it receives (from the PID).
* <b>Thermocouple:</b> basically a thermometer.
* <b>Band heater:</b> heating element that fits around a pipe.
* <b>Power switch:</b> mechanical switch.
* <b>LED indicator:</b> LED that will shine with power (often found with Power switch).
* <b>Power cable:</b> common household power cable.

> Got questions about the electronics? Ask in the [Questions](https://community.preciousplastic.com/questions) section.


# 👌 Tips & tricks while making
- Alignment of the motor and couplings is key, any misalignment could cause future wear and tear. To do this we recommend drilling holes into the plates and attaching them to the motor. Align and then weld the plate in position to the frame.
- Any bolts used should be used in tandem with locking nuts to prevent them from loosening over time.
- When choosing a gearing system bear in mind that the extrusion screw applies lateral pressure into the gearbox. Avoid using linear systems that don't have a back plate such as motors found in garden mulchers.  
- Choose bearings that can handle directional load (such as a tapered bearing)
- Installing a VFD with this machine makes using it a dream.


# ♻️ Input & Output
<b>Type:</b> HDPE, LDPE, PP, PS<br>
<b>Flake size:</b> &lt;5 mm<br>
<b>Output:</b> Depends on nozzle, ±5 kg/h<br>


# ⚙️ Run & maintain
You can set the temperature from the controllers on the electronic box. The heating elements are wired into two groups - nozzle and barrel are marked on top of the controllers. The first three elements (barrel) should be set at a slightly lower temperature than the last one near the nozzle. This is to make sure the plastic gets a last boost of heat right before it comes out. Below you can see a diagram with the best settings for this machine based on our experiments (tip: you could run your own to see what works best for you). The optimal temperatures below are drawn using a motor turning at 70 rpm. If your motor turns faster you would need higher temperature as the plastic flows faster through the barrel and has less time to melt, vice-versa if the motor is slower.
> Pro-tip: Make a stand for your output/mould to stabilize it and make your life easier.


### How to operate the extruder                
1. Heat the machine to the desired temperature.                    
2. Wait 20 minutes.                            
3. Add desired plastic in the hopper.                            
4. Turn on the motor.                             
5. The material that comes out of the machine for the first 2 minutes is to clean the machine from old plastics from previous sessions.               
6. The machine is now ready for production!



# 🔓 Troubleshooting
- Machine Jams? Change the poles in motor wiring to reverse.

- The most common problem with the extrusion is having an output that is not uniform. There are a few reasons why this could happen:    
1. The plastic can be dirty, clogging the nozzle and making it difficult for the plastic to get out.
2. Two different types of plastic are mixed together, common causes for this can be contamination in the sorting stage or plastic left in the barrel from previous activity. In this case, one plastic type melts while the other doesn’t obstructing the plastic flowing through the nozzle.
3. The temperature is not high enough and the plastic in the barrel does not manage to fully melt.                            
4. You can solve the above problems by checking the integrity and purity of the raw material or by raising the temperature. Upon adjusting your process make sure to empty the entire barrel before attempting to make a new product

# 🌦 Pros & cons
Pros | Cons
--- | ---
Continuous output     | Complex to build
Relatively cheap | Not built to run long
Large products possible |  Output is low
User Friendly |

<a name="community"></a>

# 🌎 Built by the community

Recyclers around the world have built their own versions of the extruder. Here are a few you can get ready-made on the Bazar.

<div class="j-slideshow">
<div>
<img style="margin-left: 0; width: 100%; height: 500px; object-fit: contain;" src="../assets/Build/community/benchtop-extruder.jpg" alt="Benchtop Extruder by Precious Plastic Melbourne" /><p style="height: auto;"><b>Benchtop Extruder</b> by Precious Plastic Melbourne 🇦🇺<br>
A small hand-cranked extruder made for schools and education. Light, safe and ready to use out of the box, with an optional motor upgrade. <a href="https://bazar.preciousplastic.com/machines/extruder/extruder-fully-built/zephyr-bros-benchtop-extruder/">See it on the Bazar →</a></p>
</div>
<div>
<img style="margin-left: 0; width: 100%; height: 500px; object-fit: contain;" src="../assets/Build/community/vivalab-portable-extruder.jpg" alt="Portable Extruder by VIVA Lab" /><p style="height: auto;"><b>Portable Extruder</b> by VIVA Lab 🇵🇹<br>
The original Precious Plastic extruder, improved and redesigned to come apart, so it's easy to take to workshops and events. Open-source design, with speed and direction control. <a href="https://bazar.preciousplastic.com/machines/extruder/extruder-fully-built/complete-precious-plastic-machine-set-portable-version-clone-en/">See it on the Bazar →</a></p>
</div>
<div>
<img style="margin-left: 0; width: 100%; height: 500px; object-fit: contain;" src="../assets/Build/community/c2po-extruder.jpg" alt="C2-PO by L'Atelier des Recycleurs Fous" /><p style="height: auto;"><b>C2-PO</b> by L'Atelier des Recycleurs Fous 🇫🇷<br>
A sturdy, CE-certified extruder built by one of the co-designers of the V4 shredder. Made almost entirely with local parts, runs on 230V, and the design is open source. <a href="https://bazar.preciousplastic.com/machines/extruder/extruder-fully-built/c2po-extrusion-machine-ce-certified-clone/">See it on the Bazar →</a></p>
</div>
<div>
<img style="margin-left: 0; width: 100%; height: 500px; object-fit: contain;" src="../assets/Build/community/emk2-extruder.jpg" alt="EMK2 by plasticpreneur" /><p style="height: auto;"><b>EMK2</b> by plasticpreneur 🇦🇹<br>
A CE-certified extruder developed with industrial extrusion experts, for bigger objects and material testing. Comes with extra safety features, like an automatic stop if metal or wood gets in the barrel. <a href="https://bazar.preciousplastic.com/machines/extruder/extruder-fully-built/extruder-emk2-plasticpreneur-ce-certified-clone/">See it on the Bazar →</a></p>
</div>
</div>

Looking for more? [See all extruders made by the community →](https://community.preciousplastic.com/library?sort=MostRelevant&category=19&q=extruder)

Built your own version? [Share it in the library](https://community.preciousplastic.com/library) so others can learn from it.


# 🙌 Useful Links
- [Bigger version: Extrusion Pro](https://community.preciousplastic.com/academy/build/extrusionpro)
- [Upgrade: Compression screw](https://community.preciousplastic.com/how-to/upgrade-your-extrusion-screw)
- [Project: Beam Mould](https://community.preciousplastic.com/library/make-a-mould-to-extrude-beams)
- [Project: Flat Nozzle](https://community.preciousplastic.com/library/make-a-flat-nozzle-for-the-extrusion-machine)
- [Project: Different Textures](https://community.preciousplastic.com/library/extrude-different-textures)
- [Project: Bench](https://community.preciousplastic.com/library/make-a-bench-with-beams)
- [Project: Shelf](https://community.preciousplastic.com/library/make-a-shelf-with-sheets--beams)
- [Project: Glass Beams](https://community.preciousplastic.com/library/make-glass-like-beams)
- [Buy an extruder, parts or moulds on the Bazar](https://bazar.preciousplastic.com/machines/extruder/)
- [Find an extrusion workspace near you on the map](https://community.preciousplastic.com/map)
- Running an extrusion workspace? [Create an organisation account](https://community.preciousplastic.com/sign-up/organisation) and get on the map.

<p class="note">Got a question? Head to the <a href="https://community.preciousplastic.com/questions">Questions</a> section and connect with recyclers around the world. Learned something others could use? <a href="https://community.preciousplastic.com/library">Share it as a project in the library</a>, so everyone can learn from it.</p>

> Everything in the Academy is free and open source, thanks to people who support us every month. <a href="https://community.preciousplastic.com/support">Become a Supporter</a>.
