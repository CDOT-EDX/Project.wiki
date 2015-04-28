`Slide class properties:`

    type
        (string) - simple/highlights)
    options
        showAvatars
        showSlideContros
        showStatus
        showControls
        showBorder
    activeIndex
        (integer which keeps track of the active audio of the slide)
    slideContent
        ...
    audioFiles
        (string array)
    slideAudios
        (Popcorn obj array / html audio element array)
    slideHasListened
        (bool array)
    slideElements
        slideControls
            previous
            play
            pause
            replay
            next
        courseControls
            back
            continue
    timer
    

In order to initialize a slide, the following syntax can be used:

    var anySlide = new AVIATION.common.Slide();

or

    var anySlide = new AVIATION.common.Slide({ options }, { slideContent }, { audioFiles });