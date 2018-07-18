Nach dem editieren der stringlist.properties Datei bist du nun bereit einen genaueren Blick auf die config.java Datei zu werfen.<br/><br/>
Diese Datei sieht ungefähr so aus:<br/><br/>
**Pic1**<br/>
![ExampleImage](https://i.imgur.com/zlJVdRb.png)<br/><br/>
Die ersten Dinge sind sehr leicht zu editieren wie der Map-Ersteller Name (Dein Name) oder der Name des Launchers.<br/>
**Beachte:** Editiere NUR die Teile innerhalb **" "** dessen! (In diesem Bild mit grüner Farbe hinterlegt)<br/><br/>
`public String mapcreator = "HERE_YOU_CAN_ENTER_YOUR_NAME";`<br/><br/>
Weiterhin habe einen genaueren Blick auf die Pfade (z.B. in _image_logo_ (siehe Pic1)). Das `/img/launchericon.png` ist ein interner Pfad zu diesem Ordner:<br/><br/>
**Pic2**<br/>
![img_folder_image](https://i.imgur.com/qJBtcCq.png)<br/><br/>
Bitte beachte und merke dir das da es später, besonders beim Hauptinhalt noch wichtig wird!<br/><br/>
Wähle für `mapfoldername` dein Map-Ordner-Name. Dieser sollte in jedem Omsi Ordner exakt der selbe sein! z.B.: Wenn dein Mapname "_maps/Meine Map_" ist dann solltest du es in Vehicles/Announcements ebenfalls "Meine Map" ("_Addons/Meine Map_" oder "_Vehicles/Announcements/Meine Map_") nennen! 
<br/><br/>
Die nächsten Dinge sind etwas komplizierter. Nun fügst du die Inhalte (maps, sceneryobjects, splines etc.) zum Launcher hinzu. Habe dazu erst einmal einen genaueren Blick auf das unterer Bild:<br/><br/>
**Pic3**  
![image_content_install](https://i.imgur.com/9bEl1xk.png)<br/><br/><br/>
**addons_path:**<br/>
Im ersten Feld `addons_path` fügst du alle Pfade zu den **Ordnern** hinzu. Um dies zu tun solltest du vorher jeglichen Inhalt (wie die Map oder Sceneryobjects oder auch Splines etc.) in den _**mapcontent**_ Ordner packen (du kannst mit einem Rechtsklick im package explorer bei dem mapcontent-Ordner machen und dort zu _Show In_ und dann _System Explorer_ gehen um den Ordner normal anzeigen zu lassen).<br/><br/>
Dann füge, wie im Pic3 zu sehen, den Inhalt in die Liste getrennt durch "", "", ..... ein<br/><br/>
**addons_name:**<br/>
In the `addons_name` your placing the name of the addons in the same order as in the previous step (Example: If your first addons is _\\Sceneryobject\\Rumpelhans\\Train_ than you can name the first addon_name _Rumpelhans - Train_).<br/><br/>
**mapcontent_installmap:**<br/>
Here you add simply all main directory where content is inside (eg. Sceneryobjects, Splines ...). This is important for the installation process. All of this listed directory will be copied with their content into the OMSI2 main directory<br/><br/>
**AIList, Parklist and Repaints:**<br/>
I will explain all these three things in once because their are the same in their base configuration. Easy add the path, like in the previous settings, where you're AILists, parking lists and repaints stored. I recommend to put these things in the following structure `\\Addons\\_special` and then `ailist` or `parklist` or `repaints`.<br/><br/>
The Ailist and parklist folder should be have the name of the ailist (eg. MAN EN92 and Default Cars) and inside there the ailist.cfg or parklist_p.txt. There will be placed later automatically in the map folder when they were chosen in the launcher. For the repaints its necessary to name the content directory like the Bus (eg. \\Addons\\_special\\repaints\\MAN EN92) and inside there your .hof-file and the texture.<br/><br/>
**Links / Footer:**<br/>
And last but not least the links for the buttons in footer. Place here one of your socialmedia link (eg. Twitter or Facebook) and link to Direct Map Download aswell as a link to your Omsi Forum thread.<br/><br/>
**Tip:** I recommend to not change the names of images. Instead replace the existing image files with your own.
<br/><br/><br/>
[<- Vorheriger Schritt](https://github.com/EgoLeX/omsimaplauncher/wiki/Los-gehts-...) || [Nächster Schritt ->](https://github.com/EgoLeX/omsimaplauncher/wiki/Advanced-Editing)