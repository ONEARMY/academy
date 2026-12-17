---
id: compression
title: Build a Compression Machine
sidebar_label: Compression
---

<div class="videocontainer">
  <iframe width="800" height="400" src="https://www.youtube.com/embed/ogI8kt0w43Y" frameborder="0" allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
</div>

<style>
:root {
  --highlight: #f29094;
  --hover: #f29094;

}
</style>
<div class="videoChapters">
<div class="videoChaptersMain">

# Build a Compression Machine

### What is this machine?

The compression machine is basically an electric kitchen oven to heat the plastic, and a compression mechanism (a carjack) to apply pressure to your mould. The process is slower than the other Precious Plastic machines but it allows for larger moulds to be used. It can be used to create raw material, like sheets or shapes that can be further worked on to make new products and gives a specific flake-like look to the plastic (which looks amazing!).


> Pro-tip: The compression machine is good for testing and trying. But for steady production we advise an extrusion or injection machine. Want to make bigger sheets? Have a look at the [Sheetpress](https://community.preciousplastic.com/academy/build/sheetpress).

</div>
<div class="videoChaptersSidebar">

### Video Chapters

- 00:00 Introduction
- 00:39 Make the oven
- 03:51 Framework
- 04:55 Press system
- 08:02 Electronic
- 11:21 How it works

</div>
</div>

### Which version should I build?

We've improved the compression machine over the years, and so has the community. Here's what you'll find:

| | Version | What it is |
|---|---|---|
| 🎬 **From the video** | Compression 2.0 | The version explained on this page. Great to understand how compression works. [See the project](https://community.preciousplastic.com/library/compression-machine-20) |
| ⭐ **Latest Precious Plastic version** | Compression 2.1 | The press sits under the oven, so you can heat one mould while another cools. Faster, and easier to build. [See the project](https://community.preciousplastic.com/how-to/compression-machine-21) |
| 💪 **Bigger version** | Sheetpress | For large sheets and more production. [See the Sheetpress](https://community.preciousplastic.com/academy/build/sheetpress) |
| 🌎 **Community versions** | Different designs | Compression machines built by recyclers around the world. [See them below](#community) |

**Planning to build one?** We recommend the [2.1](https://community.preciousplastic.com/how-to/compression-machine-21). Watch the video to understand the basics, then use the 2.1 files to build. Note: we're no longer developing the compression machine ourselves, so 2.1 is the latest version from us.

**Don't want to build it yourself?** You can buy a ready-made compression oven or sheet press from machine builders on the [Bazar](https://bazar.preciousplastic.com/machines/sheetpress/sheet-press-fully-built/).

# 📓 Technical information

These specs are for the version in the video. For Compression 2.1, check [its project page](https://community.preciousplastic.com/how-to/compression-machine-21).

📓 Type | Compression Machine
--- | ---
💎 Version | 2.0
💰 Price new material in NL | +/- €350 (2019 prices)
💰 Price scrap material in NL | +/- €150 (2019 prices)
⚖️ Weight | 30 kg
📦 Dimensions | 500 x  590 x 1590 mm
⚙️ Compression | 2t car jack
🔌 Voltage | 220V
⚡️ AMP | 2.6A
♻️ Input Flake Size  | Medium, Small  |

<!--
# 🌐 3D Model
<iframe width="500" height="500" src="https://b2b.partcommunity.com/community/partcloud/embedded.html?route=embedded-viewer&name=Compression+Basic+V2.0&model_id=96647&portal=b2b&noAutoload=false&autoRotate=false&hideMenu=true&topColor=%23dde7ed&bottomColor=%23ffffff&cameraParams=false&varsettransfer=" frameborder="0" id="EmbeddedView-Iframe-96647" allowfullscreen></iframe>
-->



# 🛠 Required machinery & skills
Build Compression  | Machines needed | Skills needed
--- | ---| ---
<img style="margin-left: 0;" src="../assets/build/thumb-compression.jpg" width="100"/>  | - Drill press <br> - Welding machine (not specific) <br> - Angle grinder | - Welding (intermediate) <br> - Assembling (intermediate) <br> - Electronics (intermediate)

Don't have the machines or skills? You can find a builder near you on the [map](https://community.preciousplastic.com/map), or buy a ready-made machine on the [Bazar](https://bazar.preciousplastic.com/machines/sheetpress/sheet-press-fully-built/).

# ⚡️ Electronic box
Explanation of the electric components inside this machine. More information and schematics can be found in the download-kit.

* <b>PID Controller:</b> the brains of the machine where you can set your desired temperatures. It will send power to the heaters until PV (point variable) matches the SV (set value). It does this using readings from the thermocouple and the SSR.
* <b>SSR:</b> the Solid State Relay is an electronic ‘switch’ that opens and closes depending on the signal it receives (from the PID).
* <b>Thermocouple:</b> basically a thermometer.
* <b>Band heater:</b> heating element that fits around a pipe.
* <b>Power switch:</b> mechanical switch.
* <b>LED indicator:</b> LED that will shine with power (often found with Power switch).
* <b>Power cable:</b> common household power cable.

> Pro-tip: Here is a [good forum topic about electronics](https://davehakkens.nl/community/forums/topic/the-big-electronics-topic/)

# 👌 Tips & tricks while making

- Look around for second hand or scrap ovens.
- Try to make the hole into the oven only as big as it needs to be. This will save on insulation.
- Have a look at the Compression v2.1 update before diving into these plans.

# ♻️ Input & Output


<b>Type:</b> HDPE, LDPE, PP, PS<br>
<b>Output:</b> 1 part per 40 minutes. Depends largely on the mould.<br>


# ⚙️ Run & maintain

The compression is simple to understand and very powerful if properly mastered. It can be operated by one person alone most of the time. Once again, the creation process is very connected with moulds and mould making. If you have a precise mould you can create beautiful products. The mould we provide is very basic so everyone can understand the process, but we encourage you to look into making new moulds that can be useful in your area.

### How to operate the compression               

### Startup

1. Turn the oven on and set the desired temperature.
2. Wait 20 minutes for the desired temperature to be reached.

### Production

1. Weigh the required amount of material for your mould + 20%.
2. Fill the mould with material.
3. Put the upper part of the mould on the plastic.
4. Put the mould in the oven.
5. Leave it for 15 minutes.
6. Turn the mould 180° in the oven.
7. Leave it for another 15 minutes.
8. Compress the mould.
9. Take the mould out of the oven.
10. Put clamps on the mould to keep the pressure.
11. Place another mould in the oven.

### Cooldown
1. Turn off the oven.
2. Once it's cool enough to handle safely, clean any melted plastic from the inside of the oven.
3. Clean the inside of the oven from molten plastic.
4. Tips & tricks while using
5. It is advisable to heat up the plastic until melted and then apply pressure.
6. Don’t be hasty, make sure the plastic is fully melted in the mould.

# 🔓 Troubleshooting
- Plastic over-flows from one side of the mould. This is often the result of misalignment between the mould, pressing plate or the oven itself. Make sure everything is as much as possible parallel to the ground.
- Product gets stuck to the mould. Try softly heating the mould to ease the release or try to apply a layer of mould-release to the mould.

# 🌦 Pros & cons
Pros | Cons
--- | ---
Easy to manufacture     | Process is slow
Can use found oven | Mould size limited to oven
Runs on 220V |  Not energy efficient
Bigger products than injection    |
Unique patterns |  

<a name="community"></a>

# 🌎 Built by the community

Recyclers around the world have built their own versions of the compression machine. Here are a few you can build yourself or buy ready-made.

<div class="j-slideshow">
<div>
<img style="margin-left: 0; width: 100%; height: 500px; object-fit: contain;" src="../assets/Build/community/mini-press.jpg" alt="Mini Press" /><p style="height: auto;"><b>Mini Press</b><br>
A small, human-powered press for compression moulding. Simple to build with basic welding and laser-cut parts. Also available as a kit on the Bazar. <a href="https://community.preciousplastic.com/how-to/how-to-build-mini-press-">See the project →</a></p>
</div>
<div>
<img style="margin-left: 0; width: 100%; height: 500px; object-fit: contain;" src="../assets/Build/community/self-compressing-oven-mould.jpg" alt="Self-Compressing Oven Mould" /><p style="height: auto;"><b>Self-Compressing Oven Mould</b><br>
No machine needed: a spring-loaded mould that presses itself in a normal oven. A great low-cost way to start making sheets. <a href="https://community.preciousplastic.com/how-to/self-compressing-oven-mould-for-making-sheets">See the project →</a></p>
</div>
<div>
<img style="margin-left: 0; width: 100%; height: 500px; object-fit: contain;" src="../assets/Build/community/compressor-oven-21.jpg" alt="Compressor Oven V2.1 by Andy's Recycling Machines" /><p style="height: auto;"><b>Compressor Oven V2.1</b> by Andy's Recycling Machines 🇪🇸<br>
Built on the Precious Plastic 2.1 design, with a hydraulic jack instead of a car jack. For small sheets up to 30×30 cm. <a href="https://bazar.preciousplastic.com/machines/sheetpress/sheet-press-fully-built/v2.1-compressor-oven-most-economical-way-to-get-pressing">See it on the Bazar →</a></p>
</div>
<div>
<img style="margin-left: 0; width: 100%; height: 500px; object-fit: contain;" src="../assets/Build/community/bio-press-20.jpg" alt="Bio Press 2.0 by Studio MBB" /><p style="height: auto;"><b>Bio Press 2.0</b> by Studio MBB<br>
A 20-ton heated press that works as a compression machine and for testing new materials beyond plastic. <a href="https://bazar.preciousplastic.com/extras/heated-mould-press-bio-press-2.0-compression-moulder-20-ton-2000-watt-220vac-clone">See it on the Bazar →</a></p>
</div>
</div>

Looking for more? [See all community compression projects →](https://community.preciousplastic.com/library?category=19&q=compression) · [See compression moulds on the Bazar →](https://bazar.preciousplastic.com/moulds/compression-moulds/)

Built your own version? [Share it in the library](https://community.preciousplastic.com/library) so others can learn from it.


# 🙌 Useful Links
- [⭐️ Latest version: Compression 2.1](https://community.preciousplastic.com/how-to/compression-machine-21)
- [Bigger version: Sheetpress](https://community.preciousplastic.com/academy/build/sheetpress)
- [Project: Wall Clock](https://www.youtube.com/watch?v=e_jqIvSFfI4)
- [Buy compression moulds on the Bazar](https://bazar.preciousplastic.com/moulds/compression-moulds/)
- [Find a workspace near you on the map](https://community.preciousplastic.com/map)
- Running a recycling workspace? [Create an organisation account](https://community.preciousplastic.com/sign-up/organisation) and get on the map.

<p class="note">Got a question? Head to the <a href="https://community.preciousplastic.com/questions">Questions</a> section and connect with recyclers around the world. Learned something others could use? <a href="https://community.preciousplastic.com/library">Share it as a project in the library</a>, so everyone can learn from it.</p>

> Everything in the Academy is free and open source, thanks to people who support us every month. <a href="https://community.preciousplastic.com/support">Become a Supporter</a>.
