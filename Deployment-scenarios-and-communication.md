We currently identify 5 different deployment scenarios

## 1. Single device

![1](http://s23.postimg.org/60t3v9gdj/image.jpg)

- only one (mobile) device 
- internet connection at least before and after the tournament

###Open questions

- Do we need to provide a hosted service for providing field definitions, generating printable forms and such?
<pre>
    I think a hosted service, i.e. presented/interaction through a website would be a great service. We could use this to offer the software, support and additional services. However I think we should start to setup this up only after the season. A final small remark: we should be careful creating a single point of failure.
</pre>

## 2. 1 device + central computer connected

![2](http://s14.postimg.org/k4e00grch/image.jpg)

- only one (mobile) device
- shared network always at least before and after the tournament
- no internet (necessarily)

The field definitions, team definition can be loaded from the central computer (which arrive there by any means: usb, network or manual entry). Also, the central computer can be used for printing and distributing results. Shared network may also be achieved via cable. Final ranking is available on the device during tournament, so no reliable network is necessary.

###Open questions

- the device need to be able to get data from and to the central computer. It needs to get a hold of the central ip address / dns to do that. Multicast or manual entry are the current options.

## 3. 1 device + central computer not connected

![3](http://s22.postimg.org/qs7sl1anl/image.jpg)

- only one (mobile device)
- different networks (e.g. device via gsm)
- internet connection at least before and after the tournament

Same as 2., but the two communicate via the internet instead of local network.

###Open questions

- the device need to be able to get data from and to the central computer. This cannot be done by the same means as 2., since the two are on different networks. Do we need to provide a hosted service to be able to connect the two?

## 4. Multiple devices

![4](http://s24.postimg.org/e5avbals5/image.jpg)

- multiple mobile devices
- different networks (e.g. devices via gsm)
- optional central computer
- internet connection always available

Scoring takes place on multiple devices, hence ranking cannot be achieved without them communicating. 

###Open questions

- the devices need to be able to get data from and to the central computer. This cannot be done by the same means as 2., since the two are on different networks. Do we need to provide a hosted service to be able to connect the two? 
- Do we need to provide a hosted service for providing field definitions, generating printable forms and such if a central computer is not available?

## 5. Multiple devices plus central, one network

![5](http://s23.postimg.org/r86hu4oq3/image.jpg)

- multiple mobile devices
- same networks (wifi) always available
- no internet (necessarily)

The field definitions, team definition can be loaded from the central computer (which arrive there by any means: usb, network or manual entry). Also, the central computer can be used for printing and distributing results.

Scoring takes place on multiple devices, hence ranking cannot be achieved without them communicating. 

###Open questions

- the device need to be able to get data from and to the central computer. It needs to get a hold of the central ip address / dns to do that. Multicast or manual entry are the current options.


(images created on http://draw.io)