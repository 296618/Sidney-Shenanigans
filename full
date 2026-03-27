from moviepy.editor import *
from gtts import gTTS
import os
import numpy as np
from PIL import Image, ImageDraw, ImageFont

# ===== EXTREME DEMON LEVEL =====
# Create intense text-to-speech narration
narration_text = "Sidney. The Rabies King. STOP. STOP. STOP 24/7. STOP 24/7. STOP 24/7. STOP NOW!"
language = 'en'
myobj = gTTS(text=narration_text, lang=language, slow=False)
myobj.save("sidney_narration.mp3")

# Load audio
audio = AudioFileClip("sidney_narration.mp3")
duration = audio.duration

# Video dimensions
WIDTH, HEIGHT = 1920, 1080

# Create extreme demon style clips with fast cuts and chaos
clips = []

# Create color schemes - intense and chaotic
colors = ['#FF0000', '#00FF00', '#0000FF', '#FFFF00', '#FF00FF', '#00FFFF', '#FFFFFF']
text_phrases = [
    "SIDNEY SHENANIGANS",
    "RABIES KING",
    "STOP",
    "STOP 24/7",
    "EXTREME DEMON",
    "STOP NOW",
    "S I D N E Y",
]

# Generate rapid-fire text clips with intense effects
frame_duration = 0.15  # Fast cuts - extreme demon difficulty
current_time = 0
phrase_index = 0

while current_time < duration:
    # Rotate through phrases
    text = text_phrases[phrase_index % len(text_phrases)]
    color = colors[phrase_index % len(colors)]
    
    # Create text with extreme styling
    txt_clip = TextClip(
        text,
        fontsize=np.random.randint(80, 150),
        color=color,
        bg_color='black',
        method='caption',
        size=(WIDTH, HEIGHT),
        stroke_color='white',
        stroke_width=3
    )
    
    # Random positioning - chaotic layout
    x_pos = np.random.randint(0, WIDTH - 500)
    y_pos = np.random.randint(0, HEIGHT - 200)
    
    txt_clip = txt_clip.set_duration(frame_duration).set_position((x_pos, y_pos))
    
    clips.append(txt_clip)
    
    current_time += frame_duration
    phrase_index += 1

# Concatenate all clips for extreme chaos
video = concatenate_videoclips(clips, method='chain')

# Ensure video duration matches audio
video = video.set_duration(duration)

# Set audio
final_video = video.set_audio(audio)

# Write output with high quality for EXTREME DEMON
final_video.write_videofile(
    "Sidney_Shenanigans.mp4",
    fps=60,  # 60 FPS for smooth chaos
    codec='libx264',
    audio_codec='aac'
)

# Cleanup
os.remove("sidney_narration.mp3")
print("EXTREME DEMON LEVEL VIDEO COMPLETE: Sidney_Shenanigans.mp4")
