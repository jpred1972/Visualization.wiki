
<!DOCTYPE html>
<html>
<head>
    <script src="https://d3js.org/d3.v5.min.js"></script>
    <style>
        .node circle {
            fill: #fff;
            stroke: steelblue;
            stroke-width: 1.7px;
            transition: fill 0.3s;
        }

        .node text {
            font: 12px sans-serif;
            font-weight: bold;
            text-anchor: middle;
            pointer-events: none;
        }

        .node--internal circle {
            fill: steelblue;
        }

        .node--leaf circle {
            fill: #fff;
        }

        .link {
            fill: none;
            stroke: #ccc;
            stroke-width: 1.5px;
        }

        svg text.title {
            font-size: 18px;
            font-weight: bold;
        }

        .callout {
            pointer-events: none;
            font-size: 12px;
            fill: green;
            opacity: 0;
            transition: opacity 0.3s;
        }

        .node:hover .callout {
            opacity: 1;
        }

        svg {
            background: linear-gradient(to bottom, #f2f2f2, #d9d9d9);
        }
    </style>
</head>
<body>
    <svg width="960" height="500"></svg>
    <script>
        var svg = d3.select("svg"),
            width = +svg.attr("width"),
            height = +svg.attr("height"),
            g = svg.append("g").attr("transform", "translate(40,40)");

        svg.append("text")
            .attr("class", "title")
            .attr("x", width / 2)
            .attr("y", 25)
            .attr("text-anchor", "middle")
            .text("Business Tree of Success");

        var tree = d3.tree().size([width - 80, height - 120]);

        var stratify = d3.stratify()
            .parentId(function(d) { return d.id.substring(0, d.id.lastIndexOf(".")); });

        var csvData = `id,value
Competitive Advantage,
Competitive Advantage.Digital Transformation,
Competitive Advantage.Digital Transformation.Cloud Solutions,
Competitive Advantage.Digital Transformation.Cloud Solutions.Efficiency,
Competitive Advantage.Digital Transformation.Cloud Solutions.Security,
Competitive Advantage.Digital Transformation.Cloud Solutions.Agility
Competitive Advantage.Digital Transformation.Cloud Solutions.Cost Savings,`;

        var data = d3.csvParse(csvData);

        var root = stratify(data)
            .sort(function(a, b) { return (a.height - b.height) || a.id.localeCompare(b.id); });

        var nodes = tree(root).descendants(),
            links = tree(root).links();

        var nodeGroup = g.selectAll(".node")
            .data(nodes)
            .enter().append("g")
            .attr("class", function(d) { return "node" + (d.children ? " node--internal" : " node--leaf"); })
            .attr("transform", function(d) { return "translate(" + d.x + "," + d.y + ")"; });

        nodeGroup.append("circle")
            .attr("r", 10)
            .on("mouseover", function(d) {
                d3.select(this).transition().duration(200).attr("r", 12);
                d3.select(this.parentNode).select(".callout").text("BeCloud Implemented");
            })
            .on("mouseout", function(d) {
                d3.select(this).transition().duration(200).attr("r", 10);
                d3.select(this.parentNode).select(".callout").text("");
            });

        nodeGroup.append("text")
            .attr("dy", 37)
            .style("fill", "#333")
            .text(function(d) { return d.data.id.substring(d.data.id.lastIndexOf(".") + 1); })
            .raise();

        nodeGroup.append("text")
            .attr("class", "callout")
            .attr("dy", 25)
            .style("text-anchor", "right");

        var linkGroup = g.selectAll(".link")
            .data(links)
            .enter().append("path")
            .attr("class", "link")
            .attr("d", function(d) {
                return "M" + d.source.x + "," + d.source.y
                    + "C" + (d.source.x + d.target.x) / 2 + "," + d.source.y
                    + " " + (d.source.x + d.target.x) / 2 + "," + d.target.y
                    + " " + d.target.x + "," + d.target.y;
            });

        nodeGroup.style("display", "none")
            .style("opacity", 0)
            .transition()
            .delay(function(d, i) { return d.depth * 500; })
            .style("display", "inline")
            .style("opacity", 1)
            .duration(1000);

        linkGroup.style("display", "none")
            .style("opacity", 0)
            .transition()
            .delay(function(d) { return d.source.depth * 500; })
            .style("display", "inline")
            .style("opacity", 1)
            .duration(1000);
    </script>
</body>
</html>

