---
id: extrusionprorun
title: Run an Extrusion Pro
sidebar_label: - Run it
---

<style>
:root {
  --highlight: #f29094;
  --hover: #f29094;
}
</style>

![Extrusion Pro](assets/build/extruderpro-run.jpg)

# Run and Maintain the Extrusion Pro
Hooray! You built yourself an Extrusion Pro! Let's have some fun and make some beams and bricks. Below we explain how to do this, which temperatures to use, how the workflow should be, plus the practical things to take into account like maintenance.

### Which version is this for?

| | Version | What it is |
|---|---|---|
| 📖 **On this page** | Extrusion Pro 1.0 | How to run and maintain the original Extrusion Pro. [See the project](https://community.preciousplastic.com/library/extruder-10) |
| ⭐ **Latest Precious Plastic version** | EXTPRO 1.2 | Has its own manual. [See the project](https://community.preciousplastic.com/how-to/extpro---12) |

Running a 1.2? Most of the tips below still help, but always follow your machine's own manual first.

## 🏃‍♀️ Extrude some Plastic

### How to Start

1. Put on your mask and turn on the ventilation
2. Turn on the main switch
3. Set the temperature on the 3 PIDs (see the [temperature table](https://community.preciousplastic.com/academy/build/extrusionpro))
4. Wait until the machine reaches the temperature (around 15-20 min)
5. Fill the hopper with plastic
6. Turn on the motor at slow speed to check for plastic flow
7. <i>(optional)</i> If you're using a different plastic than last time, let it run until the old plastic is pushed out and only the new one comes out.
8. The machine is now ready for production.

### Production

1. If your product needs a mould, attach it to the nozzle.
2. Press run on the VFD.
3. Adjust the flow by turning the speed up or down on the VFD (0 to 50/60 Hz).
4. Keep enough plastic flakes in the hopper while extruding to reduce chances of bubbles in the extruded plastic.

# 👌 Tips & tricks while using

Before setting up your mould, check the nozzle to see if the plastic looks homogeneous and fluid, and check the viscosity and colour.

If you change plastic, let the machine run for a minute to make sure the barrel is clean from the previous plastic type.

Shredded flakes smaller than 7 mm and rounded feed through the hopper very well. Longer and thinner flakes tend to stay stuck in the hopper. You can either granulate them to smaller grains or install a hopper vibrator to improve the feeding. Plastic granules generally allow for better feeding. Not enough of the right flakes? You can [buy them on the Bazar](https://bazar.preciousplastic.com/raw-material/plastic/).

**No plastic coming out of the nozzle and very high temperature readings?** That means there's a lot of friction in the barrel and the pressure is rising. **Shut off the machine immediately.** There is probably a clog somewhere stopping the plastic from flowing out.

### ⚠️ Always be careful and use suitable gloves when handling hot plastic!

Make sure there is always plenty of plastic in the hopper. You can hear a high-pitched squeak or metal rubbing on metal if the barrel is empty. In that case, refill the hopper or stop extruding to prevent excess wear.

# ⏳ Maintain

The extruder is a simple and robust machine. However, if you wish to keep it for a long time, we will now give you a few maintenance tips for your machine:

### Bearing lubrication

Make sure there is plenty of grease in the bearing housing. You can add a little grease with the greasing nozzle every month to make sure they are always well lubricated.

### Gear box lubrication

Depending on the type, the gear unit can be lubricated with grease or oil. Each gear unit is equipped with a lubrication plate. Check and follow the maintenance instructions from your motor and gearbox supplier.

### Barrel maintenance

Your barrel is made out of mild steel, and designed to be easy to build. You'll want to avoid rust on the inner part of the barrel. Letting the plastic cool down inside the barrel will prevent rust. If you don't use it for a long time, you can add a little silicone oil after emptying the barrel. The screw is hardened and expected to last longer than the barrel. Make a new barrel if required, or find one on the [Bazar](https://bazar.preciousplastic.com/machines/extruder-pro/extruder-pro-parts/).

### Check the tightening torque of the screws

Frequently check the tightening torque of the screws (coupler, motor adaptor, etc.) of the extruder.

# 🔓 Troubleshooting

### 2 heating elements stopped working together

If you notice that 2 heating elements wired together are not working anymore, chances are that your Solid State Relay (SSR) is the problem. Open the electronics box and verify that the wires are well connected. If the wiring is good and the LED light doesn’t turn ON on the relay, you probably need to change it.

If you change it and it still doesn’t work with the new Solid State Relay, you need to change your PID controller.

### A heating element stopped working

If you notice that a heating element is not working anymore, open the electronics box and verify that the wires are well connected and that the SSR connected to it has his LED working when you start your extruder. If you  checked that, the problem is therefore the heating collar and you need to change it.

The heating collars may stop working if you bend them out of shape too much, be careful when putting them in or removing them from the barrel.
Also don’t go over the maximum temperature of the heating collar.

### Motor overheating

The motor can overheat in a hot room, or when it runs at low speed (under 20 Hz) for a long time, because its own fan turns slower. If this happens, install an extra fan on top of the motor.

### Extrusion Screw doesn’t turn

An overload of the motor is often the main cause of a motor malfunction. Checking the error message on the VFD will guide you to the reasons for the shutdown ( In the case of the bosch rexroth efc 5610 and a converter overload there will be the code OL-1).

You can also check the conformity of the connection on the terminal plate, depending on your connection to the mains, you must connect your three-phase motor in Delta or Star mode. It affects the torque that the motor provides. If the motor shaft turns but the extrusion screw doesn't, check the tightening torque of the screw coupler. Before checking the motor wiring (delta or star), turn off and unplug the machine.

It can also be that the plastic in the hopper didn't melt enough and is still solid, or that its MFI (melt flow index) is too low, meaning it's too thick when melted for the machine.

### Foreign object in the hopper

If something falls in the hopper and blocks the screw, slowly reverse the motor. Use the reverse setting on your VFD. If you don't have one, the direction can be changed by swapping two motor phases, but only let a qualified person do this, with the machine unplugged.

Be careful not to drop metal parts in the hopper. You can pull metal objects out of your flakes with a magnet. Remove the barrel to take out any debris if necessary.

### Output plastic not uniform

The most common problem with the extrusion is having an output that is not uniform. There are a few reasons why this could happen :

1. Dirty plastic may have clogged the nozzle making it difficult for the clean plastic to get out.
2. Two different types of plastic are mixed together, common causes for this can be contamination in the sorting stage or plastic left in the barrel from previous activity. In this case, one plastic type melts while the other doesn’t and obstructs the plastic flowing through the nozzle.
3. The temperature is not high enough and the plastic in the barrel does not manage to fully melt.
4. You can solve the above problems by checking the integrity and purity of the raw material or by raising the temperature. Upon adjusting your process make sure to empty the entire barrel before attempting to make a new product.

# 📍 Running an extrusion workspace?

[Create an organisation account](https://community.preciousplastic.com/sign-up/organisation) to get on the map, so people nearby can find you and bring you their plastic.

<p class="note">Got a question? Head to the <a href="https://community.preciousplastic.com/questions">Questions</a> section and connect with recyclers around the world. Learned something others could use? <a href="https://community.preciousplastic.com/library">Share it as a project in the library</a>, so everyone can learn from it.</p>

> Everything in the Academy is free and open source, thanks to people who support us every month. <a href="https://community.preciousplastic.com/support">Become a Supporter</a>.

