# Final Project – Multitool Attachment

## Objective

Choose a problem that can be addressed with 3D printing/laser cutting and develop an initial design concept.

## Part 1

### Research

#### Spiral Design Process

While researching the spiral design process, I found a lot of different websites that promoted the spiral model for software engineers. When I looked up mechanical engineering, I was left with mechatronics a result. This doesn't mean that it is only used by tech people, but I thought it was interesting that it was promoting this model for software engineers rather than for general use.

<p align="center">
  <img src="spiral_model.png" alt="spiral model" style="width:100%; height=auto"/>
</p>

The spiral design process is a design process that likes to think of different design ideas while mitigating risks at the same time. It is a very powerful design model because each design that you come up with should build on the last, making a better product in the end. There are four main phases to the spiral design process: planning, risk analysis, development, and evaluation.

The planning phase is the first phase you will go through, and this primarily explores the requirements, constraints, and possible ideas for the problem you're trying to solve. This makes me think of what we are doing for part 1 of this project, since we aren't trying to have a solution to our problem yet. 

Risk analysis is the second phase, and this is where you'll start on the actual design. You can go through this with you're own design process, but general strategies include creating design matricies and building/testing multiple prototypes. You will use the prototypes and data collected form this phase to then move onto the next phase.

Development is the third phase, and this is where you will create the final product of your project. I saw from a few different sources that this is where you have a proof of concept to validate your design before committing to the final product. The proof of concept seems like a final check to the whole design.

The last phase is evaluation. The evaluation step is where you look at your final product and compare it to the criteria you set in the planning phase. Does the design meet the requirements you set? Does the design work as intended? Are there any failures/flaws that are noticeable and can be improved upon? These are the types of questions you'll ask yourself during this phase.

This design process is useful for this project because it will allow me to identify weaknesses in my designs early, leading to constant improvement and a better final product. Even if I don't fully use this design process, I would like to at least incorporate the design matrix into my design process. I think this will be helpful in removing bias in designs while giving what should be the best design.

#### FDM Anisotropic

FDM anistropic parts refer to how some areas of the part are mechanically weaker compared to others due to the way it was 3D printed. When I research it, the main reason for this happening is the layer by layer process along the z-axis. MLC lists three properties that make this the main reason: molecular structure, mechanical properties, and infill patterns.

Plastic polymers are formed from chemical chains, which grow stronger when melted. This is good when 3D printing since filament has to be melted in order to be 3D printed; however, the heat from the layers proceeding may only heat up portions of the layer before it, creating weak points in the material.

The mechanical property that can produce anisotropic parts is the layer by layer process 3D printers go through. The layer by layer process will create these visible lines between each layer. Those visible lines are potential stress points in the design and could cause the part to fail. Cracks can form on these lines, separating that layer from the rest of the design.

The infill pattern selected will dictate how strong your part will actually be. Since FDM parts aren't completely solid, the infill pattern and percentage will be the only support your part will have in the middle. If the wrong infill pattern is selected, it could cause higher stresses than normal, causing the part to break.

To avoid these weaknesses, you can adjust the printer settings for temperature and speed to enhance the molecular bonds, align the design in a certain way to minimize the visible lines left by the 3D printer, and research what the best infill will be for the job you want that part to do.

#### SLA Shrinkage

SLA shrinkage is where your part shrinks or deforms during the curing process of SLA printing. The material you're using affects how much your part will shrink. According to BFoxDoc, ABS will shrink about 8% and PLA will shrink only 2%. The two main reasons for the shrinkage is due to thermal expansion/contraction and changes at the molecule level.

SLA uses a laser to run over liquid resin, causing the resin to solidify in whatever pattern the laser went over it in. This process is an exothermic reaction, meaning that a lot of heat is generated. The change from hot to cold can cause the part to warp and deform if not designed properly. This process happens again once you try to bake your part during the curing process. This means there are two parts in the SLA design process that can shrink your part through thermal expansion and contraction.

Looking at it at the molecular level, the resin changes from small molecules to long-chain polymers. During this process, shrinkage is impossible to avoid.

Based on my previous designs for SLA and my research, I really need to add a certain percentage onto my dimensions in order for my part to be the correct size. I haven't had a successful print using SLA yet, so I really need to pay attention to the material properties. If I use SLA, I will need to look up the shrinkage rate for grey v5 or clear v5. It depends which I decide to use. I also think it is good to leave me part by itself after curing to let the sticky surface kind of dissipate before testing.

#### Laser Cut Kerf

Laser cut kerf is the material the laser burns away while it cuts through whatever material you're using. The kerf can change a lot depending on the machine you are using and the material you are using.

The machine being used is important to take into consideration since the quality of laser can vary greatly from machine to machine. The higher quality lasers will have a smaller kerf than the less quality lasers, and is important to take into considerations.

The material is what really affects the kerf, since this changes the kerf on the same machine multiple times. Not only do the mechanical properties of that material come into play, but also the thickness of that material. The thicker that material is, the harder it will be for the laser to cut through it. This could cause more material to be burned away than normal, increasing the kerf. Here is a table of general kerf sizes from CutLaserCut

<p align="center">
  <img src="kerf_tendicies.png" alt="kerf table" style="width:100%; height=auto"/>
</p>

If you don't take the kerf into account, your parts may not fit the way you want them to fit if they fit together at all. We didn't really have issues with our laser cuttting project, however this made our smaller parts not fit as well as we wanted them to. 

#### Resources

- [https://teachingagile.com/sdlc/models/spiral](https://teachingagile.com/sdlc/models/spiral)
- [https://www.projectmanager.com/blog/proof-of-concept-definition](https://www.projectmanager.com/blog/proof-of-concept-definition)
- [https://blog.unisquareconcepts.com/designing/spiral-design-thinking-process-and-its-phases/](https://blog.unisquareconcepts.com/designing/spiral-design-thinking-process-and-its-phases/)
- [https://www.mlc-cad.com/resources/3d-printing/why-fdm-3d-prints-are-weaker-on-the-z-axis-anisotropy-explained/](https://www.mlc-cad.com/resources/3d-printing/why-fdm-3d-prints-are-weaker-on-the-z-axis-anisotropy-explained/)
- [https://facfox.com/docs/kb/one-common-failure-for-sla-the-material-deformation](https://facfox.com/docs/kb/one-common-failure-for-sla-the-material-deformation)
- [https://formlabs.com/support/Warping-SLA/](https://formlabs.com/support/Warping-SLA/)
- [https://www.machinemfg.com/things-you-should-know-about-laser-cut-kerf/](https://www.machinemfg.com/things-you-should-know-about-laser-cut-kerf/)
- [https://cutlasercut.com/drawing-resources/expert-tips/laser-kerf/](https://cutlasercut.com/drawing-resources/expert-tips/laser-kerf/)

### Problem Definition

When I first was assigned this project, I asked all of my friends and family if there were any issues that they were experiencing that they would like to have a solution to. There were only three people that responded to this question, but one of them wanted a full solar system setup for their house, which is well outside the scope of this class. So I only have two problems from friends and family

#### Wireless Flash Drive

The first person that responded was my older brother. He is a computer science major, and he suggested designing a wireless flash drive that is faster than the current Bluetooth flash drives. I thought this was a unique issue, which is why I took it into consideration, but I have absolutely no idea how to do this. To get a better understanding of this topic, I decided to email my mechatronics professor to see if he had any insight.

<p align="center">
  <img src="flash_dirve_bluetooth.gif" alt="bluetooth flash drive" style="width:100%; height=auto"/>
</p>

I unfortunately didn't get any response to my email, so I decided to ask him after class. He said that is really hard to increase the speed of wireless flash drives. His reasoning is that the internet likes to send information one way, and this creates a lot of noise while using Bluetooth. The physical connection from your flash drive can filter out the noise created, creating a faster connection speed. The only way he suggested getting around this problem was to connect your device through WiFi, so that you could send large packets of data through WiFi. 

<p align="center">
  <img src="flash_drive_wifi.jpg" alt="wifi flash drive" style="width:100%; height=auto"/>
</p>

I started to think about how I can actually create this, and I don't really have a clear vision. Using the manufacturing methods we learned from class, I could make a PETG body and then an SLA cap to the flash drive, but the software to actually make this flash drive work sounds a little complicated for me to figure out. For this reason, I am not going to move forward with this design.

#### Sanding Tool Attachment

The other person that responded to my message was my mom. She is currently working on remodeling a kitchen and is in the process of sanding and painting the cabinet doors. The issue she is currently having is using an attachment that will keep sandpaper in place while sanding the decorative trim on the kitchen cabinets. She recommended some type of velcro method or a clamp mechanism to keep the sandpaper in place.

<table style="width:100%;">
  <tr>
    <td style="width:33%; align="center"">
      <div style="font-size:18px; text-align: center;">
        <b>Trim on a kitchen cabinet</b>
      </div>
      <img src="cabinet_trim.jpg" alt="cabinet trim" style="width:100%; height:auto;">
    </td>
    <td style="width:33%; align="center"">
      <div style="font-size:18px; text-align: center;">
        <b>Current attachment she has</b>
      </div>
      <img src="current_attachment.jpg" alt="current attachement" style="width:100%; height:auto;">
    </td>
    <td style="width:33%; align="center"">
      <div style="font-size:18px; text-align: center;">
        <b>Cabinet and attachment comparison</b>
      </div>
      <img src="together.jpg" alt="together" style="width:100%; height:auto;">
    </td>
  </tr>
</table>

I think this idea is a lot more doable with the manufacturing processes that we have learned in this class, so I am more intrigued by this issue. If I want to proceed with this, I would need to get the model of the tool she is using so that I can look up the dimensions to actually fit in parts into a tool. The only thing that concerns me is that power tools will cause high stress on the material, making me worried that FDM will break when in use.

#### Car Attachment

The next issue also came from my mom, and she said that she currently doesn't have an compartments in her car to hold and organize smaller items such as pens and chap stick. There currently is this thin 3D printed container stuck just below the AC, but there are no walls inside the container to organize/separate everything in there. The container is also deeper than the height of a chap stick, making it hard to grab chap stick if it falls over on the bottom.

<p align="center">
  <img src="car_container.jpg" alt="car container" style="width:100%; height=auto"/>
</p>

There are a lot of possible solutions to this problem, and is very doable. I don't really have any concerns about using two manufacturing types because it seems like this would be a good use for FDM and laser cutting. The only thing that I didn't like about this issue is that I feel like there is already a solution to this problem if you just look up anything online. I am sure they're overpriced though, making it worth making.

### Problem Selection

Although I thought these were great problems to design, I was stuck between the car attachment and the tool attachment. The benefits of doing the car attachment is the simplicity of it and because I already have a pretty clear idea of what I want to do in my head. It would also play towards my strengths since I think FDM and laser cutting were my best projects. The disadvantages of doing the car attachment is that I wouldn't feel like I really made anything that beneficial. After all, if she really want her compartment to be organized, she could just put some pieces of cardboard in there. That would do the same thing as a fully designed part.

The benefits of doing the tool attachment is that I think my mom would actually use that attachment for a lot of different projects and that I would feel like I made something useful. The disadvantages of doing the tool attachment is that it will be much harder than any of these projects besides the wireless flash drive and I would have to use my worst manufacturing process so far: SLA. With the design I have in mind, I feel like SLA would be the main manufacturing process used, which could lead to a lot of issues for me.

With all of that in mind, I have decided that I will be trying to create the tool attachment. Even though this will be the harder of the two, I think that this will help me understand how to use SLA and provide a useful part to my mom. The current idea I have in mind is to curve the already designed attachment my mom showed me and then put two slots in the middle of the part. This will be made from the resin. I will then use FDM to create a part to go into those lots, which should hole the sandpaper into place. That way she can send the trim at different angles and not worry about the sandpaper falling off. 

### Concept Development

What the attachment is actually going to look like is this U-shaped piece that has two little slots offset from the walls. Those two little slots will be where you feed the sandpaper through. I was thinking that you can then use a second part to clip and hold that sandpaper in place. Doing so should keep the sandpaper attached while being able to sand more rounded edges. Here is a drawing of what I am thinking.

<p align="center">
  <img src="initial_design.jpg" alt="initial drawing" style="width:100%; height=auto"/>
</p>

#### CAD

##### Main Part

I had issues doing the actual universal fit onto my part, so I measured the width of an already established part and used that for the width of my attachment. My attachment also won't have the universal fit because I am still unsure how to actually develop it. This may cause problems in my design later if I can't figure it out.

<table style="width:100%;">
  <tr>
    <td style="width:60%; text-align: center; vertical-align:middle;">
      <img src="box_sketch.png" alt="box sketch" style="width:100%; height:auto;">
    </td>
    <td style="width:40%; padding:28px; vertical-align:middle;"">
      <div style="font-size:14px;">
        I first wanted to create the section that would attach to the tool. To do this, I just created a box that had the dimensions as the part I measured.  
      </div>
    </td>
  </tr>
  <tr>
    <td style="width:60%; text-align: center; vertical-align:middle;">
      <img src="box_extrude.png" alt="box extrude" style="width:100%; height:auto;">
    </td>
    <td style="width:40%; padding:28px; vertical-align:middle;"">
      <div style="font-size:14px;">
        I then extruded this design by 0.31in. I thought this would be a good enough thickness to keep the SLA from cracking. This little box will have a universal fit on it so that I can attach it to the multitool.
      </div>
    </td>
  </tr>
  <tr>
    <td style="width:60%; text-align: center; vertical-align:middle;">
      <img src="neck_sketch.png" alt="neck" style="width:100%; height:auto;">
    </td>
    <td style="width:40%; padding:28px; vertical-align:middle;"">
      <div style="font-size:14px;">
        Next, I created the sloped face that all of the attachments have so that your hand doesn't hit against the floor. To keep dimensions simple, I just used 1in from the bottom and then put it at a 45 degree angle from the y-axis. I then offset it to the same thickness as the part with the universal fit on it. 
      </div>
    </td>
  </tr>
  <tr>
    <td style="width:60%; text-align: center; vertical-align:middle;">
      <img src="neck_extrude.png" alt="neck extrude" style="width:100%; height:auto;">
    </td>
    <td style="width:40%; padding:28px; vertical-align:middle;"">
      <div style="font-size:14px;">
        I then extruded this sketch to the same width as the part with the universal fit. 
      </div>
    </td>
  </tr>
  <tr>
    <td style="width:60%; text-align: center; vertical-align:middle;">
      <img src="arc_sketch.png" alt="arc sketch" style="width:100%; height:auto;">
    </td>
    <td style="width:40%; padding:28px; vertical-align:middle;"">
      <div style="font-size:14px;">
        I could now actually start working on the sanding part. To do this, I created a plane that is even with the bottom of the last part I just made. I then created a sketch that connects the two edges with an arc. I made the arc have a 90 degree angle to make it easier when designing the clip.
      </div>
    </td>
  </tr>
  <tr>
    <td style="width:60%; text-align: center; vertical-align:middle;">
      <img src="arc_extrude.png" alt="arc extrude" style="width:100%; height:auto;">
    </td>
    <td style="width:40%; padding:28px; vertical-align:middle;"">
      <div style="font-size:14px;">
         I then extruded this to 2in because I thought that would be enough surface to sand what my mom needs to sand. 
      </div>
    </td>
  </tr>
  <tr>
    <td style="width:60%; text-align: center; vertical-align:middle;">
      <img src="arc_removal.png" alt="arc removal" style="width:100%; height:auto;">
    </td>
    <td style="width:40%; padding:28px; vertical-align:middle;"">
      <div style="font-size:14px;">
        This left some corners on my design, so I created another sketch and then matched the edges of the areas I didn't want to include in my attachment. I then cut those edges out of the design.
      </div>
    </td>
  </tr>
  <tr>
    <td style="width:60%; text-align: center; vertical-align:middle;">
      <img src="slots_sketch.png" alt="slots sketch" style="width:100%; height:auto;">
    </td>
    <td style="width:40%; padding:28px; vertical-align:middle;"">
      <div style="font-size:14px;">
        The last thing I had to do was create some slots for the sandpaper to feed through and the clip to attach to. To do this, I just offset every wall on the curved part of my design. This gave me two boxes that should be perfect as slots for the clip and sandpaper.
      </div>
    </td>
  </tr>
  <tr>
    <td style="width:60%; text-align: center; vertical-align:middle;">
      <img src="slots_extrude.png" alt="slots extrude" style="width:100%; height:auto;">
    </td>
    <td style="width:40%; padding:28px; vertical-align:middle;"">
      <div style="font-size:14px;">
        I then extruded that sketch through the entire design to finish the main part of my design.
      </div>
    </td>
  </tr>
</table>

##### Clip

<table style="width:100%;">
  <tr>
    <td style="width:60%; text-align: center; vertical-align:middle;">
      <img src="clip_sketch.png" alt="clip sketch" style="width:100%; height:auto;">
    </td>
    <td style="width:40%; padding:28px; vertical-align:middle;"">
      <div style="font-size:14px;">
        I started designing the clip by creating the distance between the two slots. When I measured it, it was 1.51in. I then created two boxes that were the same dimensions as the slots I created but with my tolerance applied to them: 0.05in.
      </div>
    </td>
  </tr>
  <tr>
    <td style="width:60%; text-align: center; vertical-align:middle;">
      <img src="clip_extrude.png" alt="clip extrude" style="width:100%; height:auto;">
    </td>
    <td style="width:40%; padding:28px; vertical-align:middle;"">
      <div style="font-size:14px;">
        Next, I extruded the whole design by 0.465in. This should give me enough space to add a bridge between the two boxes and add fits at the bottom.
      </div>
    </td>
  </tr>
  <tr>
    <td style="width:60%; text-align: center; vertical-align:middle;">
      <img src="bridge.png" alt="bridge" style="width:100%; height:auto;">
    </td>
    <td style="width:40%; padding:28px; vertical-align:middle;"">
      <div style="font-size:14px;">
        I then connected them with a bridge that is 0.1in thick. 
      </div>
    </td>
  </tr>
  <tr>
    <td style="width:60%; text-align: center; vertical-align:middle;">
      <img src="snap_fit_sketch.png" alt="snap fit sketch" style="width:100%; height:auto;">
    </td>
    <td style="width:40%; padding:28px; vertical-align:middle;"">
      <div style="font-size:14px;">
        The last thing I needed to do was create the fits on the bottom to lock everything into place. To do so, I recreated my arc from the main part of the attachment. I then offset that by my tolerance to create a little lip that should just snap into place.  
      </div>
    </td>
  </tr>
  <tr>
    <td style="width:60%; text-align: center; vertical-align:middle;">
      <img src="snap_fit_extrude.png" alt="snap fit extrude" style="width:100%; height:auto;">
    </td>
    <td style="width:40%; padding:28px; vertical-align:middle;"">
      <div style="font-size:14px;">
        I then extruded this sketch by my tolerance again because I didn't want it to be too big to where it won't fit in the slot.
      </div>
    </td>
  </tr>
  <tr>
    <td style="width:60%; text-align: center; vertical-align:middle;">
      <img src="removal2.png" alt="Material removal" style="width:100%; height:auto;">
    </td>
    <td style="width:40%; padding:28px; vertical-align:middle;"">
      <div style="font-size:14px;">
        Similar to the main attachment, I then cut off the extra material. I followed the same technique to do so.
      </div>
    </td>
  </tr>
</table>

##### Assembly

Now that both of the parts are completed, I put it all into an assembly. When I first put it into an assembly, I noticed that the bridge on my clip was too large, so I had to change that 1.51in dimension to 1.46in. Once I did that, everything looked like I lined up how I wanted it to. It's not perfect, but that's okay since this is just a concept design and not my final design.

<p align="center">
  <img src="initial_assembly.png" alt="Initial Assembly" style="width:100%; height=auto"/>
</p>

If you are curious about my CAD files, here is my [main part](Initial_Design.SLDPRT), my [clip](Initial_clip.SLDPRT), and my [assembly](initial_design.SLDASM).

### Testing Critical Features

The most important part of my design is probably the universal attachment. Even though I couldn't figure out how to make my own universal attachment on my part, I was able to find other designs online that did. This was the first part that I found with the universal fit: [oscillating saw blade](Hoja-de-sierra-multitarea.SLDPRT). Below is a picture of it

<p align="center">
  <img src="Hoja-de-sierra.JPG" alt="Online attachment" style="width:100%; height=auto"/>
</p>

If I can use the universal fit on this attachment, it will allow me to test with different tolerances. I decided to test my designs using the laser cutter because it would be much cheaper to use than SLA. It will also give me an understanding of how tight the tolerances actually are on the multitools.

<table style="width:100%;">
  <tr>
    <td style="width:60%; text-align: center; vertical-align:middle;">
      <img src="fit_test_sketch.png" alt="fit test" style="width:100%; height:auto;">
    </td>
    <td style="width:40%; padding:28px; vertical-align:middle;"">
      <div style="font-size:14px;">
        To test this on my own, I had to somehow isolate the universal fit to be by itself. To do this, I found out you could copy and paste sketches into CAD designs. Knowing this, I copied the dimensions of where the universal fit is and then pasted the sketch onto that now copied surface. Doing so should leave me with just the universal fit and the area it's own.
      </div>
    </td>
  </tr>
  <tr>
    <td style="width:60%; text-align: center; vertical-align:middle;">
      <img src="fit_tet_scale.png" alt="fit test scale" style="width:100%; height:auto;">
    </td>
    <td style="width:40%; padding:28px; vertical-align:middle;"">
      <div style="font-size:14px;">
        I realized I pasted the sketch in backwards, so I flipped it around and then extended the material it covered. Using this extended material, I mirrored the design over the middle so that I had two different universal fits.
      </div>
    </td>
  </tr>
  <tr>
    <td style="width:60%; text-align: center; vertical-align:middle;">
      <img src="indicator.png" alt="indicator" style="width:100%; height:auto;">
    </td>
    <td style="width:40%; padding:28px; vertical-align:middle;"">
      <div style="font-size:14px;">
        I then scaled one of the universal fits by 0.95 so that it matched the tolerance I was looking for. To know which one is which, I created a line above the fit that I scaled down.
      </div>
    </td>
  </tr>
  <tr>
    <td style="width:60%; text-align: center; vertical-align:middle;">
      <img src="test_inkscape.png" alt="test inkscape" style="width:100%; height:auto;">
    </td>
    <td style="width:40%; padding:28px; vertical-align:middle;"">
      <div style="font-size:14px;">
        Now that I had my part, I put exported the top face as a DXF file, and then imported it into inkscape. Nothing stood out to me as strange, so I decided to export it to epilogue.
      </div>
    </td>
  </tr>
  <tr>
    <td style="width:60%; text-align: center; vertical-align:middle;">
      <img src="test_epilogue.png" alt="test epilogue" style="width:100%; height:auto;">
    </td>
    <td style="width:40%; padding:28px; vertical-align:middle;"">
      <div style="font-size:14px;">
        When I exported it into inkscape, I made sure to import the correct materials and selected vector. I used the default settings for that because it has not failed me yet.
      </div>
    </td>
  </tr>
</table>

Once I laser cut my design, here is what it looked like. I thought it came out well, but when I went to home depot, I realized that the universal fit I copied was too large for the actual tool. This means the part I looked at online also did the universal fit incorrectly or something weird happened during copying and pasting the sketch. To make the most of my design, I overlapped what the connecting parts should be and see if the holes are big enough. When I compared both sides, I didn't notice a difference at all, so this made me come to the conclusion that my tolerance isn't large enough to be affected by the universal fit. I should be able to print at the nominal value, and it should still attach to the multitool as intended.

<p align="center">
  <img src="test_print.jpg" alt="test print" style="width:100%; height=auto"/>
</p>

I also took note of the diameter of the fit on the tool because that would be crucial to know when I try to find a new universal fit for the final design. The universal fit looks like a circle with some legs poking out of it, so if I can find a fit that matches this diameter, there is a good chance that it will fit on the multitool as well.

### Video

<p align="center">

<iframe
  width="800"
  height="450"
  src="https://www.youtube.com/embed/Qxka1Fmd9Es"
  title="Final Project Part 1"
  frameborder="0"
  allowfullscreen>
</iframe>

</p>

## Part 2

### Feedback

When I went to class for feedback on my design, I felt a little bad because I didn't have any parts 3D printed. I thought that we were supposed to get feedback and then print out our design, but that seems to not be the case. Looking past that, I had three people review my design: James McAdam, Jack Brandon, and Juan MSCV.

#### Feedback from James McAdam

<table style="width:100%;">
  <tr>
    <td style="width:50%; text-align: center; vertical-align:middle;">
      <img src="james1.jpg" alt="front page of james" style="width:100%; height:auto;">
    </td>
    <td style="width:50%; text-align: center; vertical-align:middle;">
      <img src="james2.jpg" alt="back page of james" style="width:100%; height:auto;">
    </td>
  </tr>
</table>

Looking at James's feedback, it looks like I presented my design pretty clearly. He didn't have many concerns about the resin or the quality of the part. His only real concern is the fit that will attach the clip to the main part. I think that is good feedback, and I will take that into consideration when redesigning. I kind of knew that my fit approach wasn't the greatest, so I will have to redesign it.

#### Feedback from Jack Brandon

<table style="width:100%;">
  <tr>
    <td style="width:50%; text-align: center; vertical-align:middle;">
      <img src="jack1.jpg" alt="front page of jack" style="width:100%; height:auto;">
    </td>
    <td style="width:50%; text-align: center; vertical-align:middle;">
      <img src="jack2.jpg" alt="back page of jack" style="width:100%; height:auto;">
    </td>
  </tr>
</table>

Looking at Jack's feedback, he seemed to have more feedback. His concerns revolved around the shrinkage of the SLA component. He is saying that it would be hard to 100% get the dimensions correct when doing a snap fit between PLA and SLA if I just print the PLA component without printing the SLA component first. His other feedback was to try and make it modular so that it can be used for other attachments as well.

My initial thoughts about the feedback is that I knew the shrinkage of the resin would be tough. I have had issues with it on every single one of my resin prints; however, I was thinking if I measured the final print with calipers and then adjusted my design to match those measurements, it should work just fine. I am not sure how to make it modular with the current design, so I will have to ask others what they would do and reconsider some parts.

#### Feedback from Juan MSCV

<table style="width:100%;">
  <tr>
    <td style="width:50%; text-align: center; vertical-align:middle;">
      <img src="juan1.jpg" alt="front page of juan" style="width:100%; height:auto;">
    </td>
    <td style="width:50%; text-align: center; vertical-align:middle;">
      <img src="juan2.jpg" alt="back page of juan" style="width:100%; height:auto;">
    </td>
  </tr>
</table>

Juan's feedback is saying that the tolerances for my snap fit shouldn't be an issue if I measure them with calipers, but he said I should check the vibration data on the resin I am using to make sure it doesn't break when used. Other than that, he just said I needed to get the dimensions correct.

I didn't think the resin would be an issue because I thought that the resin would be pretty thick and dense, making it hard to crack even if it is more brittle than I wanted. I am not sure how thick I can make it because I am pretty sure tools have a max thickness it supports. I am not sure on the vibrations though, and I definitely need to take that into account.

### Refinement

With my feedback, I wasn't really sure where to go with my approach. When I asked Dr. Fagan about my design, his main concern was the material. He was saying that the attachment part could easily shatter the resin and become pretty dangerous to use. This is kind of what my teammates were telling me as well. His suggestion was to make the attachment part out of wood because wood is a stronger material than resin. That should minimize the stress on the universal fit.

Making the universal attachment part out of wood complicates things because that means I would either have to make the whole attachment out of wood or make some type of fit to attach the 3D printed part to the laser cut part. I wasn't really sure which design approach would be best, but I decided to make just the attachment part out of wood while the rest is made out of PETG.

I also wanted to change how my sand paper attached to my design. I don't like the snap fit I had original designed, and I think it would be better if I could slide the sand paper into the part and then press down on it with another piece of wood. I think this would better secure the sandpaper to the part. To do this, I would have to get rid of the sloped edges I had previously. I think that is fine because if I round the edges to my part, you could use the rounded sides to get into the grooves.

#### Universal Fit

When making the universal fit, I decided to use the kerf I found in Lab #9. It seemed pretty consistent and should work for this project as well. That means the tolerance for the laser cut part will be 0.016in. That is roughly how much material is burned away during laser cutting.

<table style="width:100%;">
  <tr>
    <td style="width:60%; text-align: center; vertical-align:middle;">
      <img src="inspo.png" alt="inspiration" style="width:100%; height:auto;">
    </td>
    <td style="width:40%; padding:28px; vertical-align:middle;"">
      <div style="font-size:14px;">
        The first thing I wanted to create is the universal fit. I found a new design online that showed their parts being attached to an actual tool, so I thought it would be much more trustworthy than the previous design I found.
      </div>
    </td>
  </tr>
  <tr>
    <td style="width:60%; text-align: center; vertical-align:middle;">
      <img src="universal_fit.png" alt="universal fit" style="width:100%; height:auto;">
    </td>
    <td style="width:40%; padding:28px; vertical-align:middle;"">
      <div style="font-size:14px;">
        To make sure I didn't accidentally scale the design, I opened the file as is and isolated the part in that file. I couldn't change any of the dimensions in the file for some reason, but the diameter of the fit looks correct based on the measurements I took when testing out my previous universal fit.
      </div>
    </td>
  </tr>
  <tr>
    <td style="width:60%; text-align: center; vertical-align:middle;">
      <img src="universal_fit_bolt_box.png" alt="bolt box attachment" style="width:100%; height:auto;">
    </td>
    <td style="width:40%; padding:28px; vertical-align:middle;"">
      <div style="font-size:14px;">
        The next thing I had to do was create an attachment to the rest of the part. I decided to create a box design that has the same width as the universal attachment and a length of 1.5in. I thought 1.5in would be plenty of length to clear the mulitool while adding a hole to connect the main part with the universal fit. 
      </div>
    </td>
  </tr>
  <tr>
    <td style="width:60%; text-align: center; vertical-align:middle;">
      <img src="universal_fit_bolt.png" alt="bolt attachment" style="width:100%; height:auto;">
    </td>
    <td style="width:40%; padding:28px; vertical-align:middle;"">
      <div style="font-size:14px;">
        I now had to make a hole for where a bolt will go to attach the universal fit with the rest of the design. I wanted the bolt to have a diameter of 0.5in, so I made the diameter of the hole 0.484 to account for the kerf. I then wanted the bolt to be 90 thousandths of an inch from the back wall so that I made sure to clear the multitool when attaching the bolt.
      </div>
    </td>
  </tr>
  <tr>
    <td style="width:60%; text-align: center; vertical-align:middle;">
      <img src="universal_fit_inkscape.png" alt="universal fit inkscape" style="width:100%; height:auto;">
    </td>
    <td style="width:40%; padding:28px; vertical-align:middle;"">
      <div style="font-size:14px;">
        Both of the CAD files were done, so I imported both of them into inkscape. I then lined them up to make sure they connected correctly. Once they were aligned, I deleted the line created from where the bolt will go. This gave me a perfect outline for what I wanted my universal fit to look like.
      </div>
    </td>
  </tr>
  <tr>
    <td style="width:60%; text-align: center; vertical-align:middle;">
      <img src="universal_fit_epilogue.png" alt="universal fit epilogue" style="width:100%; height:auto;">
    </td>
    <td style="width:40%; padding:28px; vertical-align:middle;"">
      <div style="font-size:14px;">
        I then imported the inkscape file into epilogue. I made sure to select vector and apply the settings for 3mm wood. I was questioning whether or not I should do more than 1 cycle, but I decided to keep it as 1 cycle.
      </div>
    </td>
  </tr>
</table>

Here is a picture once I laser cut it.

<p align="center">
  <img src="laser_cut_universal_fit.jpg" alt="laser cut universal fit" style="width:100%; height=auto"/>
</p>

#### Main Part

Before I made any changes to the design, I created an equation table with important values I needed. The main values I was worried about was the fit between the laser cut wood and the PETG components.

<p align="center">
  <img src="equation_table.png" alt="equation table" style="width:100%; height=auto"/>
</p>

##### Universal Fit Connection

<table style="width:100%;">
  <tr>
    <td style="width:60%; text-align: center; vertical-align:middle;">
      <img src="fit_cutout_sketch.png" alt="fit cutout sketch" style="width:100%; height:auto;">
    </td>
    <td style="width:40%; padding:28px; vertical-align:middle;"">
      <div style="font-size:14px;">
        The first thing I wanted to do was make a slot that could fit the universal fit part inside of it. To do this, I created a box that used the global variables I created for the universal fit. I made sure that everything was centered.
      </div>
    </td>
  </tr>
  <tr>
    <td style="width:60%; text-align: center; vertical-align:middle;">
      <img src="fit_cutout_extrude.png" alt="fit cutout extrude" style="width:100%; height:auto;">
    </td>
    <td style="width:40%; padding:28px; vertical-align:middle;"">
      <div style="font-size:14px;">
        I then extruded this sketch by the slot_length variable with the tolerance added on the end. This should be the perfect length for the universal fit part.
      </div>
    </td>
  </tr>
  <tr>
    <td style="width:60%; text-align: center; vertical-align:middle;">
      <img src="fit_hole_location.png" alt="fit hole location" style="width:100%; height:auto;">
    </td>
    <td style="width:40%; padding:28px; vertical-align:middle;"">
      <div style="font-size:14px;">
        Next, I needed to create a hole to match where I put the hole on the universal fit. I used the slot_length global variable and subtracted it by 0.3in when measuring from the front of the connection. I did this because that should be how far the universal fit slides in subtracted by the radius and tolerance. Since the tolerance was already included in the location, that is why I kept the diameter is 0.5in.
      </div>
    </td>
  </tr>
  <tr>
    <td style="width:60%; text-align: center; vertical-align:middle;">
      <img src="fit_hole_location_extrude.png" alt="fit hole location extrude" style="width:100%; height:auto;">
    </td>
    <td style="width:40%; padding:28px; vertical-align:middle;"">
      <div style="font-size:14px;">
        I then cut out the material so that the bolt could connect the two parts.
      </div>
    </td>
  </tr>
</table>

##### Sanding Part

With my new design, I basically had to delete this entire section of the part. The new design will be a flat design with a slot cutout through the interior of the section for a wood piece to slide through.

<table style="width:100%;">
  <tr>
    <td style="width:60%; text-align: center; vertical-align:middle;">
      <img src="base_sketch.png" alt="base sketch" style="width:100%; height:auto;">
    </td>
    <td style="width:40%; padding:28px; vertical-align:middle;"">
      <div style="font-size:14px;">
        Since the sanding part is flat again, I created a box on the bottom of the neck that will go out 2in, similar to my initial design. I decided to add extra surface by making another box that is 1in towards the universal attachment. I was thinking that you could wrap the sandpaper around the back, creating a larger surface to sand from.
      </div>
    </td>
  </tr>
  <tr>
    <td style="width:60%; text-align: center; vertical-align:middle;">
      <img src="base_extrude.png" alt="base extrude" style="width:100%; height:auto;">
    </td>
    <td style="width:40%; padding:28px; vertical-align:middle;"">
      <div style="font-size:14px;">
        I then extruded this by my slot thickness plus 3mm. The slot thickness is so that I can slide my wood block into the slot and the 3mm is just to add material onto the design.
      </div>
    </td>
  </tr>
  <tr>
    <td style="width:60%; text-align: center; vertical-align:middle;">
      <img src="sandpaper_sketch.png" alt="sandpaper sketch" style="width:100%; height:auto;">
    </td>
    <td style="width:40%; padding:28px; vertical-align:middle;"">
      <div style="font-size:14px;">
        Next, I needed to create a cutout for the wood block to slide into. TO do this I went to the front of my sanding part, and created a sketch on the very edge. I made the width of the slot equal to the slot_width global variable + the tolerance variable. I did the same thing with the thickness but with the slot_thickness variable. I then centered the design and created a little area at the top the sand paper can fold over. The dimensions isn't incredibly important, which is why there are no equations associated with it.
      </div>
    </td>
  </tr>
  <tr>
    <td style="width:60%; text-align: center; vertical-align:middle;">
      <img src="sandpaper_extrude.png" alt="sandpaper extrude" style="width:100%; height:auto;">
    </td>
    <td style="width:40%; padding:28px; vertical-align:middle;"">
      <div style="font-size:14px;">
        I then extruded this sketch 1.75in so that it would take up most of the sandpaper attachment part. This should maximize the sandpaper that can be attached to my design.
      </div>
    </td>
  </tr>
  <tr>
    <td style="width:60%; text-align: center; vertical-align:middle;">
      <img src="sanding_part.png" alt="sanding part" style="width:100%; height:auto;">
    </td>
    <td style="width:40%; padding:28px; vertical-align:middle;"">
      <div style="font-size:14px;">
        My finishing touches was to copy that process to for the back ledge I made and then round all of the edges. 
      </div>
    </td>
  </tr>
</table>

##### Wood Block Weights

The finishing parts for my design are to add those wood blocks to keep the sandpaper in place. To do this, I just made sketches that used the same width I have been using for all of my previous parts with the length I made in the last design. Here are the two sketchs:

<table style="width:100%;">
  <tr>
    <td style="width:50%; text-align: center; vertical-align:middle;">
      <img src="plate1.png" alt="plate1" style="width:100%; height:auto;">
    </td>
    <td style="width:50%; text-align: center; vertical-align:middle;">
      <img src="plate2.png" alt="plate2" style="width:100%; height:auto;">
    </td>
  </tr>
</table>

I followed the same process as before when laser cutting the universal fit: import the sketches into inkscape and then print it into epilogue with the vector settings for 3mm wood. Here is a picture of the wood blocks laser cut.

<p align="center">
  <img src="wood_blocks.jpg" alt="wood blocks" style="width:100%; height=auto"/>
</p>

##### Assembly

Now that I had my designed parts, I could put everything into an assembly. To find the bolt I wanted to use, I just plugged my dimensions into ChatGPT and told it to find me a bolt that would match it on McMaster. It gave me some strange results, but I was able to find a nut and bolt that fit how I wanted it to.

<p align="center">
  <img src="final_assembly.png" alt="final assembly" style="width:100%; height=auto"/>
</p>

If you wanted to look at any of my cap files, here is a [zip file](Assem1.zip) that contains all of the files I used in the assembly. 

##### Preprocessing

The only thing that I thought was super important when 3D printing was the orientation of my part. I didn't want a bunch of supports where my laser cut parts will slide because it would make it bumpy when I remove the supports. To make sure this doesn't happen, I oriented my part vertically. That way I would only need supports on the outside of my part.

<p align="center">
  <img src="initial_orientation.png" alt="initial orientation" style="width:100%; height=auto"/>
</p>

When adding supports, all I did was select the auto painting button. This has worked for me on every project in the past, so I thought it would be fine to use for this project as well. Once I had the supports in place, I went to slicing my design. When looking at the available 3D printers, it looked like the only thing that was available was PLA, so I selected generic PLA for my print. I also increased the infill% from 15% all the way to 50% to try and withstand the vibrations from the multitool. I left all of the other settings on default, and exported it to a flash drive. The print said it will take about 1 hour and 12 minutes, which isn't as long as SLA printing.

<p align="center">
  <img src="print_orientation.png" alt="final print orientation" style="width:100%; height=auto"/>
</p>

#### Final Assembly

I forgot to record the printing process for my printed part, but I ran into no issues while printing. When it finished printing, I removed the supports and then tried to put everything together to see if it all would work. Luckily everything was able to fit on the first try. Here is what everything looks like connected without the bolt because I don't have the necessary bolt.

<p align="center">
  <img src="final_design.jpg" alt="final design" style="width:100%; height=auto"/>
</p>

I think my design turned out really well. The only thing I am concerned about is the thickness of the PLA printed part. I am worried that it may be too thin when my mom actually tests it out. I won't know until after the project is done, but it should be a simple fix if it can't hold up. All I would have to do is make the part thicker through my equation sheet.

### Presentation Preparation

I am not sure if I have to document this but here is my one slide summary for my project. I put what a multitool is on the slide just in case someone didn't know what I was talking about. I put the universal fit on there and explained what it does. I put the rest of the attachment on the slide, and explained its role. I then put the two parts together hopefully showing how the part will be used in practice.

<p align="center">
  <img src="presentation.png" alt="presentation" style="width:100%; height=auto"/>
</p>

### Final Video

<p align="center">

<iframe
  width="800"
  height="450"
  src="https://www.youtube.com/embed/kJEsgtLrEsg"
  title="Final Project"
  frameborder="0"
  allowfullscreen>
</iframe>

</p>

## Lessons Learned

I learned a lot about prototyping. I didn't show all of my different designs from design 1 to the final, but I had a lot of different ideas for how the sand paper will wrap around the attachment. Due to the nature of what I was designing for, I ran into a lot of material strength issues. I plan to develop this design further using metal; so, I learned a lot about using weaker materials to demonstrate the function of a part that may be more expensive. If I used metal from the start, it would've cost way more. Writing this down makes me think that the overall lesson I have learned from this class is using FDM printing to prototype for complex projects. I don't think this is the case for every project, but it should work for a lot of personal projects. It has also taught me that you can replace a lot of the different products you have in your house for a much cheaper cost. As long as it doesn't have as much stress as the mulitool attachment, I think 3D printing would be a good way to manufacture a lot of parts/components. 

This whole assignment took me around 27 hours to complete.
