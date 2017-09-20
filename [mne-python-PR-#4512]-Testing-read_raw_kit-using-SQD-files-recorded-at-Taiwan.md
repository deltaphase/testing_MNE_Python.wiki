Thanks to Christian Brodbeck, Teon Brooks, Yasuhiro Haruta, and developers of MNE-Python. After [PR #4512](https://github.com/mne-tools/mne-python/pull/4512) has been updated, SQD files recored from the MEG system in the Academia Sinica at Taiwan can be read directly using `read_raw_kit`. This report is a demonstration of my experience in using `read_raw_kit` with SQD data recorded in my lab. I aimed to check information of measured data and trigger onsets shown in mne-python and in MegLaboratory (v2.004A).

<br /><br />
In this demonstration, the basic information of a SQD file is in the figure below:

![](https://raw.githubusercontent.com/deltaphase/testing_MNE_Python/master/pic/demoA_00_info.png)

<br /><br />
## 1. import CON file:

```python
import mne
import matplotlib.pyplot as plt

confile = '/Users/kevinhsu/Documents/D/000_toolbox/mnepython_example/aef_004-Denoise2.con'
raw_ = mne.io.kit.read_raw_kit(input_fname = confile, stim = [192])

Extracting SQD Parameters from /Users/kevinhsu/Documents/D/000_toolbox/mnepython_example/aef_004-Denoise2.con...
Creating Raw.info structure...
Setting channel info structure...
Creating Info structure...
Current compensation grade : 0
Ready.
```

<br /><br />
## 2. check measured MEG data at an arbitrary time at 5 sensors:

```python
start, stop = raw_.time_as_index([1.999, 2.001])  # 1.999 s to 2.001 s data segment
data, times = raw_[:, start:stop]

chns_ = [54, 56, 59, 133, 136]
data = data[chns_,-1]
print data
[  6.70472031e-13   1.12097592e-12   9.90026818e-13   7.22419302e-13
   4.52229376e-13]
```

The data is shown in Tesla. Below is a snapshot showing the MEG measures at the same time at the same sensors, and the third column shows the data in fT:

![](https://raw.githubusercontent.com/deltaphase/testing_MNE_Python/master/pic/demoA_01_measuredData.png)

<br /><br />
It looks good to me!

<br /><br />
## 3. browse raw MEG data:

```python
raw_.plot(n_channels=5)
```

![](https://raw.githubusercontent.com/deltaphase/testing_MNE_Python/master/pic/data_browser.png)

upper: MegLaboratory
<br />
lower: mne-python

<br /><br />
## 4. check trigger channels

The data is recoded using the auditory-evoked field paradigm. The onset of 200Hz and 1000Hz tones can be found in trigger channel 192 and 193, respectively. Let's count the number of onsets of 200Hz condition:

```python
events = mne.find_events(raw_, stim_channel='STI 014')
print events 

35 events found
Events id: [1]
[[  6434      0      1]
 [  8844      0      1]
 [ 11002      0      1]
 ..., 
 [177009      0      1]
 [182218      0      1]
 [184425      0      1]]
```

Below is a snapshot showing onsets in channel 192 based on MegLaboratory:

![](https://raw.githubusercontent.com/deltaphase/testing_MNE_Python/master/pic/demoA_03_triggerOnsets.png)

<br /><br />
Onsets of 200Hz tones are 6s381ms, 8s791ms, 10s949ms, etc. The value of onests found by mne-python seems to be later than that by MegLaboratory. Maybe it is because that the default setting in `read_raw_kit` is to identify the offset of signals in trigger channels. Therefore, I add a parameter, slope, while importing CON file:

```python
raw_ = mne.io.kit.read_raw_kit(input_fname = confile, stim = [192], slope = '+')
events = mne.find_events(raw_, stim_channel='STI 014')
print events 

35 events found
Events id: [1]
[[  6381      0      1]
 [  8791      0      1]
 [ 10949      0      1]
 ..., 
 [176956      0      1]
 [182165      0      1]
 [184372      0      1]]
 ```

<br /><br />
 Now, onsets of stimuli are the same in both platforms ;)
 
 Let's look closer. At 3.5 second, there is an event onset in trigger channel 193. The measured values in channel 192 and 193 are:
 
(in MegLaboratory)

 ![](https://raw.githubusercontent.com/deltaphase/testing_MNE_Python/master/pic/demoA_02_trigger_measured.png)

<br /><br />
(in mne-python)
 ```python
start, stop = raw_.time_as_index([3.499, 3.501])  # 3.499 s to 3.501 s data segment
data, times = raw_[:, start:stop]

chns_ = [192, 193]
data = data[chns_,-1]
print data

[ 0.02685547  4.99755859]
 ```

<br /><br />
The numbers `[ 0.02685547  4.99755859]` are expected, as the developer says that measures in trigger channels are in Voltage.

Additionally, `read_raw_kit` imports signals of each channel/sensor. I like the way it works. It allows us to perform noise reduction in python, and to adjust onsets of events using channels that are connected with audio devices, response pads, and an optical detector. I have check measured values in these channels and they are all good!


<br /><br />
Finally, below are example scripts for performing basic analyses using mne-python and SQD files recorded in my lab.


```python
import mne
import matplotlib.pyplot as plt

kit_lay = mne.channels.layout.read_layout('KIT-TW-157.lout')

confile = '/Users/kevinhsu/Documents/D/000_toolbox/mnepython_example/aef_004-Denoise2.con'
raw_ = mne.io.kit.read_raw_kit(input_fname = confile, stim = [192, 193], slope = '+')
raw_.load_data()
raw_.filter(0, 40, phase= 'zero-double')

events = mne.find_events(raw_, stim_channel='STI 014') # event code: 1, 2
reject = dict(mag=1.5e-11)
tmin = -0.1         								# pre stimulis interval (in seconds) #
tmax = 0.5          								# post stimulus interval #

event_id = {'200Hz':1, '1kHz': 2}  
picks = mne.pick_types(raw_.info, meg= True, stim = False)    # channels to use in epochs #
baseline = (None, 0)                                                                # what to use as baseline comparison - here it's pre-stim interval #
epochs = mne.Epochs(raw_, events, event_id,tmin, tmax, proj = True, picks = picks, baseline=baseline, preload = True, reject=reject)

evoked1 = epochs['200Hz'].average()
evoked2 = epochs['1kHz'].average()

#evoked2.plot()
tmp = [evoked1, evoked2]
colors = 'yellow', 'green'
mne.viz.plot_evoked_topo(tmp, color = colors, title = 'AEF', layout = kit_lay)
```
![](https://raw.githubusercontent.com/deltaphase/testing_MNE_Python/master/pic/demo_evoked_topo.png)

<br /><br />
## 5. working with older SQD files
<br />

The MEG system at Academia Sinica was established in 2005, and there was a major upgrade during 2008-2009. The layout of MEG sensors are the same. However, some information of MegLaboratory was changed in the upgrade, such as version (v2.002 >> v2.004) and system ID (260 >> 261). This might be the reason why `read_raw_kit` can not import older files:

<br /><br />
(in MegLaboratory)

![](https://raw.githubusercontent.com/deltaphase/testing_MNE_Python/master/pic/demoC_00_info_v2002.png)

<br /><br />

```python
confile = '/Users/kevinhsu/Documents/D/000_toolbox/mnepython_example/civf_001-unpack.con'
raw_ = mne.io.kit.read_raw_kit(input_fname = confile,
                               stim = [192], slope = '+')

Extracting SQD Parameters from /Users/kevinhsu/Documents/D/000_toolbox/mnepython_example/civf_001-unpack.con...
Creating Raw.info structure...
Traceback (most recent call last):

  File "<ipython-input-49-f1215174b171>", line 3, in <module>
    stim = [192], slope = '+')

  File "/Users/kevinhsu/anaconda/lib/python2.7/site-packages/mne/io/kit/kit.py", line 814, in read_raw_kit
    preload=preload, stim_code=stim_code, verbose=verbose)

  File "<string>", line 2, in __init__

  File "/Users/kevinhsu/anaconda/lib/python2.7/site-packages/mne/utils.py", line 726, in verbose
    return function(*args, **kwargs)

  File "/Users/kevinhsu/anaconda/lib/python2.7/site-packages/mne/io/kit/kit.py", line 100, in __init__
    info, kit_info = get_kit_info(input_fname)

  File "/Users/kevinhsu/anaconda/lib/python2.7/site-packages/mne/io/kit/kit.py", line 546, in get_kit_info
    (version, revision))

 IOError: SQD file format V2R002 not supported.
```
(see the discussion in [PR #4512](https://github.com/mne-tools/mne-python/pull/4512) about this error message)

<br /><br />
On the other hand, the latest version of MegLaboratory is v2.004 and it can import old SQD files. I come out with a solution: using the latest version of MegLaboratory to save a copy of the older file. After that, I can use `read_raw_kit` to import the copy version of the older file:

(in MegLaboratory)

![](https://raw.githubusercontent.com/deltaphase/testing_MNE_Python/master/pic/demoC_00_info_v2004.png)

<br /><br />
```python
confile = '/Users/kevinhsu/Documents/D/000_toolbox/mnepython_example/civf_001-unpack-Denoise2.con'
raw_ = mne.io.kit.read_raw_kit(input_fname = confile, stim = [192], slope = '+')

Extracting SQD Parameters from /Users/kevinhsu/Documents/D/000_toolbox/mnepython_example/civf_001-unpack-Denoise2.con...
Creating Raw.info structure...
Setting channel info structure...
Creating Info structure...
Current compensation grade : 0
Ready.
```

<br /><br />
Older files can be imported now. The next thing I did was to explore the information in older files using the approach described above. The measured data and signals of trigger channels are correctly imported. In any case, working with older SQD files should be done with cautious.