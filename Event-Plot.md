The event plot script contains the `eventPlot` function. The function produces a 2-team time-series graph of the requested event(s) for a given game. The script also contains a color map containing each team's primary color, to use in the graph.

###Arguments

Argument | Description
--- | ---
**pbp.in** | The pbp file to analyze. Output from `pbp.py`
**info.in** | The info file to analyze. Output from `pbp.py`
**evnt.in** | Type of event. Possible values are the following: <table><tbody><tr><td>PSTR</td><td>Period start</td></tr><tr><td>FAC</td><td>Faceoff </td></tr><tr><td>HIT</td><td>Hit</td></tr><tr><td>STOP</td><td>Stoppage of play</td></tr><tr><td>MISS</td><td>Missed shot</td></tr><tr><td>GIVE</td><td>Giveaway</td></tr><tr><td>TAKE</td><td>Takeaway</td></tr><tr><td>SHOT</td><td>Shot on goal</td></tr><tr><td>BLOCK</td><td>Blocked shot</td></tr><tr><td>PEND</td><td>Period end</td></tr><tr><td>GEND</td><td>Game end</td></tr><tr><td>GOAL</td><td>Goal scored</td></tr><tr><td>PENL</td><td>Penalty assessed</td></tr><tr><td>CORSI</td><td>Corsi events (goal, shot, miss, block)</td></tr><tr><td>FENWICK</td><td>Fenwick events (goal, shot, miss)</td></tr></tbody></table>
**strn.in** | The strength at which the play occured. Possible values are: `EV` (even strength), `SH` (primary team short handed), `PP` (primary team on power play), `ALL`. NHL.com does not differentiate in this variable between 1 man or 2 man advantages  
**colors.in** | Vector of length two containing both team's hex colors, with names equal to team names
**show.pen** | Binary option to show or hide penalties as a shaded span on the graph 
**vline.in** | An optional event that will be displayed as vertical lines on the plot. Accepts same options as evnt.in except corsi and fenwick. 

###Output

The `eventPlot` function returns a time-series plot counting the `event` for each team. Dotted lines indicate when goals were scored. Following is a chunk of code calling `eventPlot` and the output.

```{r}
eventPlot(pbp, info, "Corsi", "Even", gameColors, show.pen = TRUE)
```

![Sample eventPlot()](https://github.com/jwillage/Hockey/blob/master/img/2015_20832.png?raw=true)