This is an android app for playing with cube based puzzles. It supports cubes of any arbitrary dimension. You can play with Rubik's cube, its derivatives like Rubik's Revenge (4x4x4), Professor's Cube (5x5x5), or a cube with random permutation like 2x3x6

#### Basic functionalities
   - [x] Control the cube by touching/swiping on its faces
   - [x] Rotate the cube as a whole, rotate individual faces
   - [x] Handle cuboid puzzles like 2x3x4, apart from the regular NxNxN cubes
   - [x] Start a new game where cube is scrambled N times
   - [x] Undo moves (up to last 30 moves)
   - [ ] Apply an algorithm (a set of saved moves) on the cube
   - [x] Detect if the cube is solved yet
   - [x] If user gives up, reveal the solution (retraces the original moves in reverse order)

### Algorithms page
   - [ ] Add a page to show basic algorithms
   - [ ] Apply an algorithm on the current cube
   - [ ] Support user defined algorithms

### My cube page
   - [ ] Let the user specify the state of a scrambled cube
   - [x] Figure out how to solve that cube (implemented for 3x3x3)
   - [ ] User should be able to trace through the steps
   - [ ] Read cube colors using the camera
   - [ ] Solve an actual physical cube (feed algorithm to a robot)

### Technical details
The cube is rendered using OpenGL (ES20)

### Known issues
#### The touch detection is not proper.
Currently, the code uses `glUnProject` to convert the 2D window coordinates to the 3D world coordinates. It works more or less fine along X axis, but as you go farther along Y or Z axis, the estimated values diverge away from the actual points. This makes it difficult to rotate the back face.