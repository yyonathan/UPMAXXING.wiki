During this sprint, we implemented a basic player movement system. Horizontal movement is handled by moving the player’s velocity toward a target speed based on input with acceleration and deceleration applied over time. This avoids instant changes in velocity and allows for smoother control when starting, stopping, or changing direction.

The jump system also has several components to improve responsiveness and control:
- Jump cut: reduces upward velocity when the jump input is released early which allows variable jump height (will not be supported in the mobile version)
- Jump buffering: stores a jump input pressed slightly before a character lands, allowing the jump to execute immediately upon touching the ground
- Coyote time: provides a short window to jump after leaving the ground
- Gravity is also dynamic by amplifying it while falling to make descent faster

Several flags support these mechanics: ground detection is performed using an area below the player, falling is determined based on vertical velocity while airborne, and jump apex detection checks when vertical velocity is near zero (and airborne).

Another important aspect of this feature is that the input handling is separated from the movement logic. PlayerInputState stores movement input, jump press/release events, and whether jump cutting is supported. KeyboardInputReader is what actually reads the input directly and populates this the aforementioned state class each frame. This structure also allows for additional input sources such as touch controls to be added without modifying the actual movement physics (this was the main motivation behind this. we love modularity!!!!)