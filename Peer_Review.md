What I liked:
I liked how Zane used `glob` to find the MRI files automatically, including files inside subfolders. I used a different approach in my own project, so it was interesting to see another way of doing this. I hadn't thought of using `glob` before, and I found it useful.

Things that could be improved:
I think it would be better to import all the required libraries at the beginning of the notebook. This would make the code more organised and easier to follow.

Also, although the MRI files are found automatically using `glob`, the filenames are typed out again in the visualisation and histogram sections. Using the file paths found earlier would make the code more flexible.

I would save the histogram before displaying it using `plt.show()`, just to keep the saving and displaying steps in a clear order.
