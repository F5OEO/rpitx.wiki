1. Input file: .wav
2. csdr convert_i16_f 
3. csdr gain_ff 4.0
4. csdr dsb_fc
5. rpitx -i - -m IQFLOAT -f <frequency> -s 48000 (FileInput is a Raw float interlaced I,Q)

