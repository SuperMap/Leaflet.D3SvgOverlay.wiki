项目整体使用Vue框架的，项目要求需要在地图上画出台风的风圈，需要用到svgOverlay图层，不知道怎么引用这个Leaf.D3SvgOverlay插件.

    import L from "leaflet"
    import '@supermap/iclient-leaflet';
    import * as d3 from 'd3'
    import request from '../config/request'
    import TyphoonPintStyle from '../assets/js/TyphoonPoint'
    import '../assets/js/leaflet-d3Layer.min.js'
