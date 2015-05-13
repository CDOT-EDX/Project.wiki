This wiki page is still being edited along with the development process...

Slide class methods:
    
    constructor()
    _initSimple()
    buildTitle( parent, content, callback, clearTitle)
    buildSlide()
    buildAvatars()
    buildContent( correctAudio, index, outerIndex, clearContent )
    buildSlideControls()
    insertLineBreak(parent)
    buildSlideAudios()
    buildStatusBar()
    buildCourseControls()
    activateTimer()
    resetTimer()
    playCurrent()
    pauseCurrent()
    playPrevious()
    playNext()
    replayAll()
    replayCurrent()
    buttonOnClickEvents()
    initButtonEvents()
    initAudioEvents()
    checkSlideControlButtons()
    activateTimer( seconds, isAuto )
    initCourseButtonEvents()
    initAudioEvents()
    checkSlideControlPlayButtons( action );
    setStatus ( action ) - set status bar depending on action: play, pause, or display the actual "action"
    activateSlide()
    resetSlide()
    redirectToPage( pageId ) - use instead of "jump_to_id"

Slide class properties:

    type
        (string) - simple/highlights)
    options
        development (if running inside a devstack, set to true)
        showAvatars
        showSlideControls
        showStatus
        showControls
        showBorder
    activeIndex
        (integer which keeps track of the active audio of the slide)
    slideContent (object array)
        title - can include any custom html if needed
            html (string/html)
            classes (string array)
            action (string) - available actions: remove
            avatar (string) - available avatars: [open, close, ...]
        content - can include any custom html if needed
            html (string/html)
            classes (string array)
            action (string) - available actions: remove, replace, append **replace is default**
            avatar (string) - available avatars: [open, close, ...]
        //classes (string)
        image 
            classes (string array)
            src (string)
        second (integer)
        audio (integer starting at index 0)
        ...
    audioFiles
        (string array)
    slideAudios
        (Popcorn obj array / html audio element array)
    slideHasListened
        (bool array)
    slideElements
        content
            title ("#slideTitle")
            innerContent ("#slideInner")
            ...
        slideControls
            previous
            play
            pause
            replay
            next
        courseControls
            back
            continue
        statusBar
    _timer // keeps track of the autoplay (no need to configure this variable)
    slideTimer // keeps track of available time for student to complete a task
    availableAvatars (key : value pairs of string) // detailed description in defaults
        
    

In order to initialize a slide, the following syntax can be used:

    var anySlide = new AVIATION.common.Slide();
    // this uses all of the defaults and should be used for testing purposes only
    // defaults are given below


or

    var anySlide = new AVIATION.common.Slide({
                     showAvatars: false,
                     showSlideControls: true,
                     showStatus: true,
                     showControls: true,
                   },
                   [{
                     title: "This is the first title that appears",
                     html: "This is the html inside the slide <b>that can be used</b>",
                     audio: 0, // reference to which audio it should be init with
                     second: 1, // which second of the audio should trigger this to appear,
                     callback: function(){} // a piece of custom code that you want to execute possibly
                     // we can use this for animating the svgs or any other actions that require code
                     // it will be executed on that second of that audio
                   }],
                   [ 
                     "firstAudio", // no extension necessary
                                   // all of the possible extensions will be created automatically
                     "secondAudio",
                     "anyAudio"
                   ]);

Default values:

      showAvatars: false
      showSlideControls: true
      showStatus: true
      showControls: true
      showBorder: true
      autoplay: true
      availableAvatars: {
          "openTom"  : "someimage.png",
          "openJane" : "someimage.png",
          "closeTom" : "anotherimage.png",
          "closeJane": "anotherimage.png",
      }
    