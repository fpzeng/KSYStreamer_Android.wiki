= 金山云直播推流Android SDK架构简介
:numbered:
//:toc: left
:icons: font
:source-highlighter: pygments

KSY Streamer Android SDK是金山云推出的 Android 平台上使用的软件开发工具包(SDK),
提供了对音视频的采集、处理、预览、编码、推流的能力，并具有强大的可扩展性。

本文将简要介绍当前推流SDK各主要模块的功能，以及开放源码的推流聚合类KSYStreamer组织这些模块的方式，
以方便开发者加强对SDK内部结构的理解，进而可以根据自己的需求使用各个模块组建自己的推流聚合类。

下图展示了SDK的pipeline设计结构图：

.Pipeline设计结构图
image::http://g.gravizo.com/source/svg/pipeline_digraph?https://raw.githubusercontent.com/wiki/ksvc/KSYStreamer_Android/graphviz5.asciidoc[Pipeline结构图]

== 各主要模块的介绍

== KSYStreamer类的组织方式

////
pipeline_digraph
digraph G {
    newrank = true;
    rankdir = LR;
    compound = true;
    fontname = "Ubuntu";
    fontsize = 14;
    node [fontname="Ubuntu", fontsize=12, shape="ellipse", color="deepskyblue", style="filled", fillcolor="skyblue"];
    Camera; Mic; bgp; bgv; bgm; ExtraAudio;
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
    VPreview [label="Video\nPreview"];
    bgp -> VMixer [style=dashed];
    bgv -> VMixer [style=dashed];
    GFilterN -> VMixer [ltail=cluster_GpuFilter];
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
        AFilter1 [label="Filter1\n(Effect)"];
        AFilterN [label="FilterN\n(Resample)"];
        AFilter1 -> AFilterN [style="dashed"];
    }
    Mic -> AFilter1 [lhead=cluster_AFilter]
    ExtraAudio [label="Extra Input\nAudio"];
    bgm [label="Background\nMusic"];
    APreview [label="Audio\nPreview"]
    AMixer [label="\nAudio\nMixer\n\n"]
    ExtraAudio -> AMixer [style=dashed]
    bgm -> AMixer [style=dashed]
    AFilterN -> APreview [style="dashed"]
    AFilterN -> AMixer
    subgraph cluster_AEnc {
        label="Audio Encoder";
        color="lightcyan2";
        bgcolor="lightcyan";
        AVCodecA [label="AVCodec"]
        MediaCodecA [label="MediaCodec"]
    }
    AMixer -> MediaCodecA [lhead=cluster_AEnc];
    Sender [label="\nMuxer&&Sender\n\n"]
    MediaCodec -> Sender [ltail=cluster_VEnc]
    MediaCodecA -> Sender [ltail=cluster_AEnc]
}
pipeline_digraph
////