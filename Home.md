Welcome to the TimeForCAKE wiki!

Simple instructions:

1. Try using one run for this as the offsets can change between runs.
2. Generate a histogram called 'h2D' using the command: `DATA->Draw("16*(DetectorHit[0]-1)+StripFront[0]:SiliconTime[0]>>h2D(binning information)","SiliconHits==1 && abs(tof)<1e4 && abs(SiliconTime[0])<1e4","col");`
3. Save this histogram to some output file - I called mine `SiliconTime_BeamData.root`.
4. Run the code in the directory with that file. It should find the maximum in the timing distribution, fit it, and then align the channels to zero.

I have not tried it with pulser data, only with silicon data. It worked OK for me that time. If you find improvements or write your own code, feel free to add it here so that it can be used by others.