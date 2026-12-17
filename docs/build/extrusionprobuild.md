---
id: extrusionprobuild
title: Build an Extrusion Pro
sidebar_label: - Build it
---
<div class="videocontainer">
  <iframe width="800" height="400" src="https://www.youtube.com/embed/3-JFVo6BDA4" frameborder="0" allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
</div>

<style>
:root {
  --highlight: #f29094;
  --hover: #f29094;
}
</style>

<div class="videoChapters">
<div class="videoChaptersMain">

# Build an Extrusion Pro

Welcome to the Extrusion Pro! This is a stronger, bigger and more robust version of our [basic extruder](https://community.preciousplastic.com/academy/build/extrusion). So if you are looking for serious production and have advanced milling and lathing skills, continue on! If you are starting out, or looking for a smaller and easier machine to build, we advise you to start with the [basic extruder](https://community.preciousplastic.com/academy/build/extrusion) (which is still badass).

> Pro-tip: Making the extruder requires fine precision and an eye for tolerances. If you are not precise enough, try to find the complex parts on the [Bazar](https://bazar.preciousplastic.com/machines/extruder-pro/). They are small and easy to ship.

</div>
<div class="videoChaptersSidebar">

### Video Chapters

- 00:07 Introduction
- 01:30 Bearing body and shaft
- 08:49 Barrel inlet
- 12:17 Barrel
- 15:13 Motor adapter
- 16:35 Hopper
- 17:39 Electronics
- 19:45 Frame
- 20:19 Final assembly
- 24:11 Maintenance and how to run

</div>
</div>

### Which version should I build?

We've improved the Extrusion Pro over the years. Here's what you'll find:

| | Version | What it is |
|---|---|---|
| 🎬 **From the video** | Extrusion Pro 1.0 | The version explained on this page and in the video. [See the project](https://community.preciousplastic.com/library/extruder-10) |
| ⭐ **Latest Precious Plastic version** | EXTPRO 1.2 | The 1.0, made safer and easier to move. [See the project](https://community.preciousplastic.com/how-to/extpro---12) |

**Planning to build one?** We recommend the 1.2. Watch the video and read this page to understand the build, then use the 1.2 files and manual.

**Don't want to build it yourself?** You can buy an Extrusion Pro, parts or moulds from machine builders on the [Bazar](https://bazar.preciousplastic.com/machines/extruder-pro/).


# 🛠 Required machinery & skills
Build Extrusion Pro  | Machines needed | Skills needed
--- | ---| ---
<img style="margin-left: 0;" src="../assets/build/thumb-extrusion-pro.jpg" width="150"/>  | - Lathe <br> - Drill press <br>- Milling machine <br> - Welding machine (TIG or MIG/MAG recommended) <br> - Torq wrench| - Welding (advanced) <br> - Machining (advanced) <br> - Assembling (intermediate)<br> - Electronics (intermediate)

Don't have the machines or skills? You can find a machine shop near you on the [map](https://community.preciousplastic.com/map), or buy a ready-made Extrusion Pro or parts on the [Bazar](https://bazar.preciousplastic.com/machines/extruder-pro/).


# 🔩 Materials and parts

### Motor selection & explanation

Look for a motor with an output torque between 80 Nm (minimum) and 120 Nm (maximum), and a power of up to 3 kW. That gives an output speed of about 220–320 rpm (assuming 90% gearbox and motor efficiency). Avoid worm gearboxes: they waste a lot of energy.

Before buying a motor, you need to be aware of the standard voltage and frequency of electricity in your country. These numbers vary worldwide and can make importing a motor complicated:

![Voltage Map](assets/ex1_map.jpg)

The coupling of your asynchronous motor (delta or star) depends on the mains voltage of your installation and the rated voltage of the motor. If your configuration is wrong the motor may run but with low torque, it may trip your building’s circuit breaker, or it could burn out your motor.


<img style="margin-left: 0; margin-top: 0px margin-bottom: 0px;" src="../assets/ex2.jpg" width="500"/>

Most Variable Frequency Drives (VFDs) are made to work with the motor connected in a Delta configuration, but check your VFD manual for more information.

![Star Delta Connectiion](assets/ex3.jpg)

### Coupling option & explanation

A Shaft Lock Cone Clamping method was chosen to clamp the extrusion screw because it can handle large torques in a small amount of space. It is also designed for easy maintenance of the extruder’s components. It is easy to install and remove the coupling from the gearbox. Be sure to use a clamp that can support a minimum 250 Nm torque.

### Hopper shape

Square feed hoppers work well, except when there is a large variation in plastic particle size and shape. The choice of hopper bottom shape is influenced by many factors. Pyramid hoppers are typically used with relatively free flowing products that are stable with time and with bulk materials with uniform pellet size. Conical vessels are relatively simple to construct and have an excellent shape to sustain internal pressures.

# ⚡ Electronic box

### Explanation of electric component roles

![PID](assets/ex4_PID.jpg)

### PID controllers:

The three PIDs control the temperature of the heating collars. Each is paired with a thermocouple that measures the temperature at a designated point in the process. These temperature sensors are extremely rugged, low-cost, and self-powered. You do need to be careful because there are many types of temperature sensors. The most common thermocouple models are J, T and K type thermocouples, which are available in pre-made forms.

### Ensure your thermocouple sensor is the same type as your PID (J,T Or K).

<img style="margin-left: 0; margin-top: 0px margin-bottom: 0px;" src="../assets/ex5.jpg" width="400"/>

The majority of PIDs are type K by default, but it is sometimes possible to use other types by changing the initial setting through the initialization mode:  

### Frequency Driver:

<img style="margin-left: 0; margin-top: 0px margin-bottom: 0px;" src="../assets/ex6.jpg" width="250"/>

A VFD (Variable Frequency Drive) controls the speed of the motor, so you can set how fast the screw turns. It also makes starting and stopping smoother, which is easier on the motor and gearbox.

> Got questions about the electronics? Ask in the [Questions](https://community.preciousplastic.com/questions) section.

# 👌 Tips & tricks while making

### Mould

At the nozzle of the machine, you can use different types of connections to attach your mould. Cam lock & dovetail are good for quick release applications, and a screw nozzle is great for products requiring high pressure output.

<img style="margin-left: 0; margin-top: 0px margin-bottom: 0px;" src="../assets/ex7.jpg" width="500"/>

You will obtain different surface finishes depending on the temperature of your mould. Preheated moulds give you a very smooth finish and cold moulds will be wavier.

<img style="margin-left: 0; margin-top: 0px margin-bottom: 0px;" src="../assets/ex8.jpg" width="500"/>

When using the machine to make beams, it is easy to see when the mould is full, but for other objects things get tricky. Here are a few tricks that we found:

- Set a timer, if you know the material flow rate and the volume of the mould
- Drill tiny exit holes (1 mm) in the mould
- For the brick, we have been using vise grips on the dovetail connection. When the pressure gets high enough, the vise grips start to open and indicate completion.

If you want to make bigger objects, a technique that works well is to create back pressure in the mould so that the plastic fills the whole section. A plunger with a high temperature silicone seal is the cheapest and most simple solution we found up to now. To increase the pressure, you can add weight to the plunger.

<img style="margin-left: 0; margin-top: 0px margin-bottom: 0px;" src="../assets/ex9.jpg" width="500"/>

When you want to make beams with a complex profile or with a plastic with a small shrink rate (such as PS), two part moulds can be a good solution to make unmoulding easier. The photo below shows a screwed flat bar that will create a groove in the beam, and minimize additional machining for its designed purpose. This kind of design reduces post processing time and prevents the creation of microplastics.

<img style="margin-left: 0; margin-top: 0px margin-bottom: 0px;" src="../assets/ex10.jpg" width="500"/>

Need a mould? Find beam, brick and other extrusion moulds on the [Bazar](https://bazar.preciousplastic.com/moulds/extruder-moulds/).

# Additional Options

### Barrel support

If you frequently use your machine with heavy moulds attached to it, you may need a barrel support to avoid bending the extruder from the repeated stresses.

You can find the technical drawings in the download kit.

<img style="margin-left: 0; margin-top: 0px margin-bottom: 0px;" src="../assets/ex11.jpg" width="500"/>

### Heating protection option

We recommend covering the barrel of the extruder to prevent burns and keep the heat in. This is especially important if other people will use your machine. To build the cover, simply cut and fold a thin steel plate by hand (a cylindrical object can be used to make the bending pattern).

You can find the technical drawings in the [library project](https://community.preciousplastic.com/library/extruder-10).

Then put insulation between the barrel and the steel plate. Different types of insulation can be used:
- Ceramic wool (best option)
- Mineral wool
- Rockwool
- Glass wool

<img style="margin-left: 0; margin-top: 0px margin-bottom: 0px;" src="../assets/ex12.jpg" width="500"/>

# 🤝 Selling what you build?

Building Extrusion Pros or parts for others? [Create an organisation account](https://community.preciousplastic.com/sign-up/organisation) as a Machine Shop to get on the map, and [sell on the Bazar](https://bazar.preciousplastic.com/apply/) to reach recyclers around the world.

<p class="note">Got a question? Head to the <a href="https://community.preciousplastic.com/questions">Questions</a> section and connect with recyclers around the world. Learned something others could use? <a href="https://community.preciousplastic.com/library">Share it as a project in the library</a>, so everyone can learn from it.</p>

> Everything in the Academy is free and open source, thanks to people who support us every month. <a href="https://community.preciousplastic.com/support">Become a Supporter</a>.

