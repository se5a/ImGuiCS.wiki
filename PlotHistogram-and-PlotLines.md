
Gotchas:  
The third parameter offsets the graph to a moving index in an array (see code)  
The last parameter is stride in *bytes* not elements. 

```
class HistogramExample
{
    float _currentFPS;
    int _frameRateIndex = 0;
    float[] _frameRates = new float[80];

    public void Display()
    {

        _currentFPS = ImGui.IO.Framerate; //get framerate from ImGui
        _frameRates[_frameRateIndex] = _currentFPS; //add the framerate to the array at the current _frameRateIndex
        //the next lines increment the index unless the index is at the last position in the array, where it starts at 0 again. 
        if (_frameRateIndex < _frameRates.Length - 1)
            _frameRateIndex++;
        else
            _frameRateIndex = 0;

        ImGui.Begin();

        //plot vars: (label, values, valueOffset, overlayText, scaleMin, scaleMax, graphSize, StrideInBytes)
        //note we're using the _frameRateIndex as the valueOffset. also note that we've set the stride to sizeof(float); 
        ImGui.PlotHistogram("Frame Rate ##FPSHistogram", _frameRates, _frameRateIndex, _currentFPS.ToString(), 0f, 10000, new ImVec2(248, 60), sizeof(float));
        ImGui.End();
    }
}
```