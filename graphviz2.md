# 测试下画图

![Alt text](http://g.gravizo.com/source/svg/custom_mark1?https://raw.githubusercontent.com/wiki/ksvc/KSYStreamer_Android/graphviz2.md)
<!---
custom_mark1
@startuml

title 流程图

(*) --> "步骤1处理"
--> "步骤2处理"
if "条件1判断" then
    ->[true] "条件1成立时执行的动作"
    if "分支条件2判断" then
        ->[no] "条件2不成立时执行的动作"
        -> === 中间流程汇总点1 ===
    else
        -->[yes] === 中间流程汇总点1 ===
    endif
    if "分支条件3判断" then
        -->[yes] "分支条件3成立时执行的动作"
        --> "Page.onRender ()" as render
        --> === REDIRECT_CHECK ===
    else
        -->[no] "分支条件3不成立时的动作"
        --> render
    endif
else
    -->[false] === REDIRECT_CHECK ===
endif

if "条件4判断" then
    ->[yes] "条件4成立时执行的动作"
    --> "流程最后结点"
else
endif
--> "流程最后结点"
-->(*)

@enduml
custom_mark1
-->

![Alt text](http://g.gravizo.com/source/svg/custom_mark?https://raw.githubusercontent.com/wiki/ksvc/KSYStreamer_Android/graphviz2.md)
<!---
custom_mark
digraph G {
    rankdir = LR;
    compound = true;
    fontsize = 14;
    node [fontname="Ubuntu", fontsize=12, shape="ellipse", color="deepskyblue", style="filled", fillcolor="skyblue"];
    Camera; Mic; bgp; bgv; Audio1; Audio2; LDAudio1; LDAudio2;
    node [fontname="Ubuntu", fontsize=12, shape="egg", color="deepskyblue", style="filled", fillcolor="skyblue"];
    VPreview; APreview; Sender;
    node [fontname="Ubuntu", fontsize=12, shape="record", color="deepskyblue", style="filled", fillcolor="skyblue"];
    Camera [label="\nCamera\nCapture\n\n"];
    subgraph cluster_GpuFilter {
        label="GPU Filter";
        color="lightcyan2";
        bgcolor="lightcyan";
        GFilter1 [label="Filter1\n(Scaler)"];
        GFilterN [label="FilterN\n(Beauty)"];
        GFilter1 -> GFilterN [style="dashed"];
    }
    Camera -> GFilter1 [lhead=cluster_GpuFilter];
    bgp [label="Background\nPicture"];
    bgv [label="Background\nVideo"];
    VMixer [label="\nGraph\nMixer\n\n"];
    bgp -> VMixer [style=dashed];
    bgv -> VMixer [style=dashed];
    GFilterN -> VMixer [ltail=cluster_GpuFilter];
    VPreview [label="Video\nPreview"];
    VMixer -> VPreview;
    subgraph cluster_CpuFilter {
        label="CPU Filter";
        shape="Mrecord"
        color="lightcyan2";
        bgcolor="lightcyan";
        CFilter1 [label="Filter1\n(Scaler)"];
        CFilterN [label="FilterN\n(Beauty)"];
        CFilter1 -> CFilterN [style="dashed"];
    }
    Camera -> CFilter1 [lhead=cluster_CpuFilter, style=dashed];
    subgraph cluster_VEnc {
        label="Video Encoder";
        color="lightcyan2";
        bgcolor="lightcyan";
        AVCodec
        MediaCodec
    }
    VMixer -> MediaCodec [lhead=cluster_VEnc];
    CFilterN -> AVCodec [ltail=cluster_CpuFilter,lhead=cluster_VEnc, style=dashed];
    Mic [label="\nMic\nCapture\n\n"]
    subgraph cluster_AFilter {
        label="Audio Filter";
        color="lightcyan2";
        bgcolor="lightcyan";
        AFilter1 [label="Filter1\n(Scaler)"];
        AFilterN [label="FilterN\n(Beauty)"];
        AFilter1 -> AFilterN [style="dashed"];
    }
    Mic -> AFilter1 [lhead=cluster_AFilter]
    AMixer [label="\nAudio\nMixer\n\n"]
    Audio1 -> AMixer [style=dashed]
    Audio2 -> AMixer [style=dashed]
    AFilterN -> AMixer [ltail=cluster_AFilter];
    APreview [label="Audio\nPreview"]
    AMixer -> APreview [style="dashed"]
    subgraph cluster_AEnc {
        label="Audio Encoder";
        color="lightcyan2";
        bgcolor="lightcyan";
        AVCodecA [label="AVCodec"]
        MediaCodecA [label="MediaCodec"]
    }
    AMixer -> MediaCodecA [lhead=cluster_AEnc];
    subgraph cluster_LDAudio {
        rankdir=TB;
        label="Low Delay Audio Module";
        color="lightcyan2";
        bgcolor="lightcyan";
        LDMic [label="OpenSL ES\nMic Capture"]
        LDFilter [label="LD Filters"]
        LDMixer [label="LD Mixer"]
        LDPreview [label="LD Audio Preview"]
        LDMic->LDFilter->LDMixer
        LDMixer->LDPreview [style=dashed]
    }
    LDAudio1 [label="Audio1"]
    LDAudio2 [label="Audio2"]
    LDAudio1 -> LDMixer [style=dashed]
    LDAudio2 -> LDMixer [style=dashed]
    LDMixer -> AVCodecA [lhead=cluster_AEnc, style=dashed];
    Sender [label="\nMuxer&&Sender\n\n"]
    MediaCodec -> Sender [ltail=cluster_VEnc]
    AVCodecA -> Sender [ltail=cluster_AEnc]
}
custom_mark
-->