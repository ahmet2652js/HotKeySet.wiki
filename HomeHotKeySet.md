Welcome to the HotKeySet wiki!
control
Local $iBtnL        = 10
Local $iBtnT        = 100
Local $iBtnGap      = 5
Local $iItemCount   = 5
Local $iBtnW        = ($iBarW / $iItemCount) - $iBtnGap
Local $iBtnSpc      = $iBtnW + $iBtnGap
Local $iBtnH        = 20
Global $cAudioLoad      = GUICtrlCreateButton("Load",       10                  , $iBtnT, $iBtnW, $iBtnH)
Global $cAudioPlayPause = GUICtrlCreateButton("Play",       10 + $iBtnSpc       , $iBtnT, $iBtnW, $iBtnH)
Global $cAudioStop      = GUICtrlCreateButton("Stop",       10 + $iBtnSpc * 2   , $iBtnT, $iBtnW, $iBtnH)
Global $cAudioMute      = GUICtrlCreateButton("Mute",       10 + $iBtnSpc * 3   , $iBtnT, $iBtnW, $iBtnH)
Global $cAudioRepeat    = GUICtrlCreateCheckbox('Repeat',   10 + $iBtnSpc * 4   , $iBtnT, $iBtnW, $iBtnH)
GUICtrlSetState(-1, $GUI_CHECKED)

; play-bar
Local $iTop = 145
Global $cAudioPlayLabel        = GUICtrlCreateLabel("", 10, $iTop, $iBarW, 20)
GUICtrlSetBkColor(-1, 0x878787) ; <<<<< Change color.