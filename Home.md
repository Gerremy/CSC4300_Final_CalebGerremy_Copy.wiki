# Final Project Wiki

## Project Information
1. Team Members: Gerremy Ferguson and Caleb Magoola
2. Date Completed: December 6th, 2023
3. Time Spent: 30 Hours combined
4. URL: https://gerremy.github.io/CSC4300_Final_CalebGerremy_Copy/final.html

## Movie Description
The title of our movie is _The Leap of Faith_. The narrative of the movie is an homage to Miles Morales, a Marvel superhero with similar superpowers to Spiderman (Peter Parker). While this concept has appeared in a variety of comics, story lines, and even other game franchises (i.e. Assassin's Creed), it is a very well-known aspect of this character's life and development. Essentially, Miles takes his leap of faith off of a tall skyscraper because despite his troubles understanding his new superpowers and losing his support system, he's determined to take control of his own destiny and future as a premier NYC hero.

Our movie is 25 seconds long and features Miles's leap of faith into him web slinging through the city and finally landing in a superhero pose. After the initial animation it zooms out indefinitely on New York City so you can see the city better.

## How we met each requirement
* List of Objects in Environment: Miles Morales (person), Trees, and City Scape
* Camera Trajectory: Zooms in as he falls and zooms out as he lands
* Scene Graph for hierarchical object: The top level of the spiderman object is mile's body. The body has five children (head, left thigh, right thigh, left upper arm, and left lower arm). Each of those objects (besides the head) has one child respectively (left calf, right calf, left lower arm, right lower arm). The final thing we did was make a web which make up four descendants of the left lower arm. In order of parent --> child it can be represented as such: left lower arm --> web1 --> web2 --> web3 --> web4.
* Textures: Building textures (windows), ground texture (asphalt), and tree textures (bark and leaves)
* Lighting: Ambient lighting and two sources of direct light (from the top and from the camera
* Extra Features: Spiderman's webbing & grid lining for city blocks

## Resources Used
* https://threejs.org/docs/#api/en/cameras/PerspectiveCamera.far
* https://threejs.org/docs/#api/en/cameras/PerspectiveCamera.zoom
* https://threejs.org/docs/#api/en/helpers/GridHelper

## Bugs
* Not a bug per say but the web doesn't actually attach to a building; it also always exists but just appears and disappears at specific points.