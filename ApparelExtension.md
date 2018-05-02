"Apparel Extension" adds extra body part tags that are checked before a piece of apparel is determined to be unwearable. This is great for adding things such as glasses, monocles, earrings, and more.

For example, here is a ThingDef for a piece of "spectacles" apparel. This can now be worn alongside a hat, instead of taking up the hat's slot.

```xml
  <ThingDef ParentName="HatMakeableBase">
	<defName>Apparel_IndSpectacles</defName>
	<label>spectacles</label>
    <description>A pair of eyeglasses that make the user look slightly smarter. Can also improve vision.
<!-- Cut out lots of code -->
    <modExtensions>
	  <li Class="JecsTools.ApparelExtension">
	    <coverage>
		  <li>Eyes</li>
            </coverage>
	  </li>
    </modExtensions>	
<!-- End of example -->
  </ThingDef>