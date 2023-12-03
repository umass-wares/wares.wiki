Welcome to the wares wiki!


# Steps to Calibrate ADC5G cards using a noise source.

Load or make sure bof file is loaded in the roach 'adc5g_tim_aleks_test_2015_Oct_14_1208.bof.gz'
   This bof file is just a snapshot block to get raw data without any other operation.

In a Python terminal **for each roach board**.
1. Initialize roach object as normal. 
   > `roach = ...`

2. Import adc_cal_tools 
   > `from wares.tools.adc5g_cal import ADC5g_Calibration_Tools`

3. Initialize adc_cal 
   > `adc_cal = ADC5g_Calibration_Tools(roach, program=True)`

4. Clear ogp values
   > `adc_cal.clear_ogp(chans=[0,1,2,3]`

5. Do OGP calibration and set OGP for each channels
   > `adc_cal.do_ogp_noise_source(rpt=2, chans=[0,1,2,3], set_ogp=True, save=True, fname='ogp_noise_chans0123.npz')`

   > `rpt` option will repeat the process of getting the raw data and calculate ogp, The final ogp values being set will be the average of the repeat.  
   > `set_ogp` option will set the calculate ogp into the ADCs.
   > `save` option will create a .npz file with the values of the ogp that are being set. 

# Updated Instructions from R2DBE (by Sandra)

1. adc5g.set_test_mode(roach2, 0)

2. adc5g.set_test_mode(roach2, 1)

3. adc5g.sync_adc(roach2)

4. opt, glitches = adc5g.calibrate_mmcm_phase(roach2, 0, ['r2dbe_snap_8bit_0_data',])

5. gstr = adc5g.pretty_glitch_profile(opt,glitches)

6. print "ADC0 calibration found optimal phase: {0:2d} [{1}]".format(opt,gstr)

7. opt, glitches = adc5g.calibrate_mmcm_phase(roach2, 1, ['r2dbe_snap_8bit_1_data',])

8. gstr = adc5g.pretty_glitch_profile(opt,glitches)

9. print "ADC1 calibration found optimal phase: {0:2d} [{1}]".format(opt,gstr)

10. adc5g.unset_test_mode(roach2, 0)

11. adc5g.unset_test_mode(roach2, 1)
