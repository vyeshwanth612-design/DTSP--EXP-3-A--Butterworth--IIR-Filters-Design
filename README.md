# EXP 3 : IIR-BUTTERWORTH-FITER-DESIGN

## AIM: 

 To design an IIR Butterworth filter  using SCILAB. 

## APPARATUS REQUIRED: 
PC installed with SCILAB. 

## PROGRAM (LPF): 
```scilab

clc;
clear;
close;

N = 4;
fc = 0.2;

hz = iir(N,'lp','butt',[fc 0],[0 0]);

[h,f] = frmag(hz,256);

plot(f,abs(h));
xlabel("Normalized Frequency");
ylabel("Magnitude");
title("IIR Butterworth Low Pass Filter");
xgrid();

```



## PROGRAM (HPF): 
```scilab

clc;
clear;
close;

N = 4;
fc = 0.2;

hz = iir(N,'hp','butt',[fc 0],[0 0]);

[h,f] = frmag(hz,256);

plot(f,abs(h));
xlabel("Normalized Frequency");
ylabel("Magnitude");
title("IIR Butterworth High Pass Filter");
xgrid();
```



## PROGRAM (BPF):
```scilab

clc;
clear;
close;

N = 4;
fl = 0.1;
fh = 0.3;

hz = iir(N,'bp','butt',[fh fl],[0 0]);

[h,f] = frmag(hz,256);

plot(f,abs(h));
xlabel("Normalized Frequency");
ylabel("Magnitude");
title("IIR Butterworth Band Pass Filter");
xgrid();
```



## PROGRAM (BSF):
```scilab

clc;
clear;
close;

N = 4;
fl = 0.1;
fh = 0.3;

hz = iir(N,'sb','butt',[fh fl],[0 0]);

[h,f] = frmag(hz,256);

plot(f,abs(h));
xlabel("Normalized Frequency");
ylabel("Magnitude");
title("IIR Butterworth Band Stop Filter");
xgrid();
```



## OUTPUT (LPF) : 

<img width="750" height="610" alt="image" src="https://github.com/user-attachments/assets/a565be98-cc14-4572-938b-53318ef10e0e" />



## OUTPUT (HPF) :

<img width="766" height="618" alt="image" src="https://github.com/user-attachments/assets/a373e2c2-03f4-49ac-8442-096ff2c9e2e9" />





## OUTPUT (BPF) : 

<img width="753" height="610" alt="image" src="https://github.com/user-attachments/assets/bc477318-747b-4360-836c-49fd275721df" />



## OUTPUT (BSF) : 

<img width="748" height="566" alt="image" src="https://github.com/user-attachments/assets/42290724-1f95-4ce1-a676-d62538f73a46" />



## RESULT: 
Thus, IIR Butterworth LPF, HPF, BPF and BSF filters were successfully designed using SCILAB, and their frequency responses were obtained.
