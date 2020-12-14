The most up-to-date FSM for ted is [found here](https://github.com/jakeparmstrong/Project-Ted/blob/master/meta/Ted_State_Machine.png); it is basically accurate except for the fact that "falling" can be arrived at by any state (just too messy already to add that)

Below is out-of-date, but I don't want to delete it just yet. Consider it archival material...



# State Descriptions
## Idle
Idle state. No keys pressed.  
idle animation played on loop  
**Get here from** _Walking_, _Falling_ (Jumping?)  
**Leave here to** _Walking_ **by** left/right pushed  
**Leave here to** _Windup_ **by** jump pushed  

## Walking
moving left/right. velocity increased to max point while keys are pushed  
walking animation on loop; flipped horizontally for left or right  
**Get here from** _Idle_, _Falling_  
**Leave here to** _Idle_ **by** left/right !pushed   
**Leave here to** _Windup_ **by** jump pushed  

## Windup
State to play windup frames of jump animation (Ted prepares to jump but doesn't take off). left/right should direct velocity.x and animation flip still  
**Get here from** _Walking_, _Idle_  
**Leave here to** _Jumping_ **by** signal animation_finished  
**Leave here to** _Idle_ **by** signal animation_finished && !(jump pushed)


## Jumping
State where Ted is in rising portion of jump. Maybe allow hold for higher jump in this state. left/right should direct velocity.x and animation flip still  
**Get here from** _Windup_  
**Leave here to** _Falling_ **by** velocity.y = 0 and !is_on_floor

## Falling
Falling animation. left/right should direct velocity.x and animation flip still  
**Get here from** _Walking_, _Jumping_; Initialization  
**Leave here to** _Landing_ **by** is_on_floor  

## Landing
Landing Animation. Basically operates as walking (left/right directs velocity.x and animation flip)  
**Get here from** _Falling_  
**Leave here to** _Idle_ **by** signal animation_finished  

# State-change events

- state == walking && no key push -> state = idle
- state == idle && player_left.pushed || player_right.pushed  -> state = walking   
- state == idle || state == walking && player_jump.pushed -> state = windup   
- state == windup && animation_finished -> state = jumping
- !is_on_floor && velocity.y == 0 -> state = falling
- state == falling && is_on_floor -> state = landing
- state == falling && animation_finished -> state = landing