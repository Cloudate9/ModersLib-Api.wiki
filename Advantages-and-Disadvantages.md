Using ModersLib and it's api has several advantages and disadvantages. It's greatest advantage is that plugins all your plugins do not need to be updated if a new version of a dependency is released (e.g. Anvil Gui, which needs to be updated to work for a new version of Minecraft). Furthermore, I maintain this project, meaning that if you only use the included dependencies, you need not do any work when a new version of minecraft is released, and the end users only need to update ModersLib for all your plugins to work with the newest version of Minecraft.


However, ModersLib's greatest strength is also it's greatest weakness. As I maintain ModersLib, you will not have fine control over what version all the dependencies are. This problem is apparent when a dependency updates it's major version, with backwards incompatible changes, breaking your plugin should end users update to the newest version. 

Example: Dependency A updates to 2.0.0, which is a complete rewrite from 1.x.x. I will add both v2.0.0 and v1.x.x in the newest update (e.g. ModersLib 1.16.5-1), maintain both v2.x.x and v1.x.x in the next update (ModersLib 1.16.5-2), and finally drop v1.x.x of Dependency A in ModersLib 1.16.5-2. 

With all this in mind consider yourself warned, and should you still want to use ModersLib, continue to the next page of the Wiki. 