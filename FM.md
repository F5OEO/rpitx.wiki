1. Input file: .wav
2. csdr convert_i16_f 
3. csdr gain_ff 2500
5. rpitx -i - -m IQFLOAT -f "$1" -s 48000

