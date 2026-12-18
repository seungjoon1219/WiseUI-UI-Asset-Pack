# WiseUI UI Asset Pack

World-space UI prefabs for the WiseUI smart-glasses AR app, made in Unity (uGUI).
This pack contains the UI prefabs, sprites and animations, plus a scene where every button can be tried with the mouse.

스마트 안경용 WISE AR UI의 유니티 UI 프리팹, 스프라이트, 애니메이션 모음입니다.

## Preview

| Main Dashboard Panel | HQS Circular UI |
|:---:|:---:|
| ![Main Dashboard Panel](Images/main_dashboard.gif) | ![HQS Circular UI](Images/hqs_circular.gif) |
| Side tab → panel expands · time and people info | 4 sections × 3-level circular fill |
| **Profile Carousel** | **Accordion** |
| ![Profile Carousel](Images/profile_carousel.gif) | ![Accordion](Images/accordion.gif) |
| Center selection · scale / alpha | Automatic height · scroll |
| **Radial Menu** | **Expandable Dock** |
| ![Radial Menu](Images/radial_menu.gif) | ![Expandable Dock](Images/expandable_dock.gif) |
| App icons unfold around the button in sequence | Stack button → icon bar expands / folds |
| **Info Callout** | |
| ![Info Callout](Images/info_callout.gif) | |
| A connector line is drawn, then the info card appears | |

> The previews were recorded in the original app. App logos shown in them are not part of this package (see [Notes](#notes)).

Common implementation:
- Structure: World Space uGUI, reusable prefabs
- Motion: Animator
- Values: runtime scripts

## Requirements

- Unity 2022.3 (made with 2022.3.60f1)
- [Mixed Reality Toolkit (MRTK) 2.x](https://github.com/microsoft/MixedRealityToolkit-Unity): used by `MRTKTouchScrollRect.cs` for hand-touch scrolling
- TextMesh Pro (Window > TextMeshPro > Import TMP Essential Resources)

## Installation

1. Download `WiseUI_UI.unitypackage` from this repository.
2. Open a Unity 2022.3 project with MRTK 2.x and TextMesh Pro set up.
3. Assets > Import Package > Custom Package... and select `WiseUI_UI.unitypackage`.
4. Click **Import**.

## Usage

### Try it with the mouse
1. Open `Assets/WiseUI_UI/Demo/WiseUI_UI_Demo.unity`.
2. Press **Play**.
3. Click the UI in the Game view. Use **Prev / Next** at the top of the Game view (or the ← / → keys) to switch prefabs.

Hand-only interactions (such as finger-touch scrolling) need MRTK input and may not react to the mouse.

### Use a prefab in your scene
1. Drag a prefab from `Assets/WiseUI_UI/Prefabs/` into your scene.
2. For a World Space canvas, set **Canvas > Event Camera** to your camera.
3. Place it in front of the user. In the original app it was positioned around the user's body with a separate placement component, which is not included here.

## Package Contents

```
Assets/WiseUI_UI/
├── Prefabs/        27 UI prefabs
├── Placeholders/   stand-in images for files that could not be shared
└── Demo/           mouse test scene + WiseUIDemoViewer.cs
```
Sprites, animations and scripts the prefabs use are imported to their original folders (`Assets/HQS`, `Assets/MenuButton_PopUP`, `Assets/UI/...` etc.).

<details>
<summary>Prefab list (27)</summary>

| Group | Prefabs |
|---|---|
| Main panel | MainPanel_Default, MainPanel_WithChild |
| Dashboard | Dashboard_Panel, Dashboard_Accordion_All, AccordionMenu |
| Mode | Mode_Default, Mode_Focus, Mode_Move, Mode_Talking |
| Mode alarm | Mode_Focus_Alarm, Mode_Move_Alarm, Mode_Talk_Alarm |
| Menu | MenuButton, MenuButton02, Menu_Popup, Menu_Recommended |
| Information | Information_Left_Root, Information_Center_Root, Information_Right_Root, Rover_Information_Left_Root, Rover_Information_RIght_Root |
| Others | HQS_Default, Profile, Clock, Heartbeat, AudioVisualizer, NotificationButton |

</details>

## Notes

- **App logos and third-party images are not included.** Brand logos (Google, Notion, Naver, KakaoTalk, Instagram, Meta, etc.), icons downloaded from the web and images from paid courses were replaced with plain stand-in images in `Assets/WiseUI_UI/Placeholders/`, with the same size and 9-slice settings. Replace them with your own icons.
- The sound clip used by AudioVisualizer is not included.
- The body-placement component (`AdaptiveUIPlacement`) and the WebView panels of the original app were made by other contributors and are not part of this package.

## Acknowledgement

This work was supported by Institute of Information & communications Technology Planning & Evaluation(IITP) grant funded by the Korea government(MSIT) (RS-2019-II191270, WISE AR UI/UX Platform Development for Smartglasses)

이 프로젝트는 2019년도 정부(과학기술정보통신부)의 재원으로 정보통신기획평가원의 지원을 받아 수행된 프로젝트임 (No.2019-0-01270,스마트 안경을 위한 WISE AR UI/UX 플랫폼 개발)

## License

WiseUI Applications are released under a MIT license.
For a closed-source version of WiseUI's modules for commercial purposes, please contact the authors : uvrlab@kaist.ac.kr, tmdwns971114@gmail.com
