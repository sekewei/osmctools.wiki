Welcome to the osmctools wiki!

By use of the 'osmconvert' tool, the binary .pbf format can be converted to the readable .osm format in XML.
The .pbf consists of the following tags:

-A __bounds__ tag describes the area between locations (minlon,minlat) and (maxlon,maxlat) which is encoded in the file.

-A __node__ tag describes the node's id, location (lon,lat), version, timestamp, changeset, uid, and user. The node can be a shop, a site, or a midpoint of a road.

-A __way__ tag describes the way's id, version, timestamp, changeset, uid, user, nd ref, and kv-tag.  The way can be open or closed. A closed way is a polygon. The way can be a road, a building, a pond, or any area.

-- nd ref is the node id used in forming the way.

-- kv-tag is a key-value tag which can describe the level or name of the road, or the attribute of the polygon.

-A __relation__ tag describes the relation's id, version, timestamp, changeset, uid, user, trr-member and kv-tag. A relation can be a bus route, outer polygons with inner polygons, or areas with holes, administrative boundaries. 

-- trr-member is a member consisting of type, ref, and role attributes. The type can be node, way, or relation whose id is referenced in ref. The role can be outer, inner, stop, subarea, label, house, street, from, to, via, admin_centre, or null. A sequence of (type,ref,role)=(node,node id,stop) trr-members may describe a set of stops in a bus/mrt route. A sequence of (type,ref,role)=(way,way id,) trr-members may describe a set of roads/tracks in a bus/mrt route. The kv-tags then describe the attributes of the route.

A sample of the .osm tags found in taiwan-latest.osm.pbf is as follows.
```
<?xml version='1.0' encoding='UTF-8'?>
<osm version="0.6" generator="osmconvert 0.8.8" timestamp="2017-08-31T20:43:02Z">
        <bounds minlat="20.72799" minlon="118.1036" maxlat="26.60305" maxlon="122.9312"/>
        <node id="25423131" lat="25.0651956" lon="121.3678464" version="2" timestamp="2010-02-13T07:22:40Z" changeset="3862180" uid="170802" user="flashwolf"/>
        <node id="25423134" lat="25.0661002" lon="121.3753244" version="5" timestamp="2016-11-11T09:19:19Z" changeset="43554501" uid="2094925" user="korte walter"/>
        <node id="25423135" lat="25.0659148" lon="121.377951" version="5" timestamp="2016-11-11T09:19:19Z" changeset="43554501" uid="2094925" user="korte walter"/>
.........
        <way id="4860738" version="9" timestamp="2015-01-08T05:08:40Z" changeset="27990267" uid="274857" user="Supaplex">
                <nd ref="31365382"/>
                <nd ref="31365442"/>
                <tag k="ref" v="1;4;110"/>
                <tag k="name" v="春日路"/>
                <tag k="lanes" v="3"/>
                <tag k="oneway" v="yes"/>
                <tag k="ref:en" v="Provincial Highway 1;Provincial Highway 4;110"/>
                <tag k="ref:zh" v="台1線;台4線;110"/>
                <tag k="highway" v="primary"/>
                <tag k="name:en" v="Chunri Road"/>
                <tag k="name:zh" v="春日路"/>
        </way>
        <way id="413338220" version="1" timestamp="2016-04-25T12:54:02Z" changeset="38856087" uid="2094925" user="korte walter">
                <nd ref="4146741346"/>
                <nd ref="4146741347"/>
                <nd ref="4146741348"/>
                <nd ref="4146741349"/>
                <nd ref="4146741346"/>
                <tag k="building" v="yes"/>
        </way>
.....
        <relation id="199038" version="25" timestamp="2015-11-01T13:36:21Z" changeset="35011579" uid="274857" user="Supaplex">
                <member type="node" ref="3639530980" role="stop"/>
                <member type="node" ref="373399546" role="stop"/>
                <member type="node" ref="373399553" role="stop"/>
                <member type="node" ref="3639530951" role="stop"/>
                <member type="node" ref="3639530940" role="stop"/>
                <member type="node" ref="3639530943" role="stop"/>
                <member type="node" ref="3639530948" role="stop"/>
                <member type="node" ref="3639530946" role="stop"/>
                <member type="node" ref="3639530950" role="stop"/>
                <member type="node" ref="3639530981" role="stop"/>
                <member type="node" ref="3639530979" role="stop"/>
                <member type="node" ref="3495094870" role="stop"/>
                <member type="node" ref="3578751641" role="stop"/>
                <member type="node" ref="3812564401" role="stop"/>
                <member type="node" ref="3497302605" role="stop"/>
                <member type="node" ref="3639530945" role="stop"/>
                <member type="node" ref="3639530942" role="stop"/>
                <member type="node" ref="3512275767" role="stop"/>
                <member type="node" ref="3639530949" role="stop"/>
                <member type="node" ref="3639530944" role="stop"/>
                <member type="node" ref="3639530947" role="stop"/>
                <member type="node" ref="3639530941" role="stop"/>
                <member type="node" ref="1945578205" role="stop"/>
                <member type="way" ref="189061485" role="depot"/>
                <member type="way" ref="205906797" role="depot"/>
                <member type="way" ref="23403472" role=""/>
                <member type="way" ref="198281410" role=""/>
                <member type="way" ref="198199191" role=""/>
                <member type="way" ref="111811873" role=""/>
                <member type="way" ref="111811915" role=""/>
                <member type="way" ref="198199170" role=""/>
                <member type="way" ref="198199196" role=""/>
                <member type="way" ref="198199155" role=""/>
                <member type="way" ref="198199183" role=""/>
                <member type="way" ref="198199182" role=""/>
                .....
                <member type="way" ref="198199185" role=""/>
                <member type="way" ref="198281406" role=""/>
                <tag k="ref" v="5"/>
                <tag k="name" v="南港-板橋-土城線"/>
                <tag k="type" v="route"/>
                <tag k="route" v="subway"/>
                <tag k="colour" v="#398AFC"/>
                <tag k="name:en" v="Nangang-Banqiao-Tucheng Line"/>
                <tag k="name:zh" v="臺北捷運 南港-板橋-土城線"/>
                <tag k="operator" v="TRTC"/>
                <tag k="description" v="Blue Line"/>
                <tag k="public_transport:version" v="1"/>
        </relation>
```
Reference: [OSM XML Format](http://wiki.openstreetmap.org/wiki/OSM_XML)