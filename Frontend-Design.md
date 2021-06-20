### Notes:
- A shared store like `react-redux` is not used here because of the scope is very small and the amount of sharing data is very less.
- The application uses only component state.
- Tried to use Functional component with react-hooks as much as possible. 

### main component hierarchy

- `App`
  - `MainRouter`
    - `withSelectedImages(AllPhotos)`
      - `ImageCard`
    - `withSelectedImages(SelectedPhotos)`
      - `ImageCard`
      - `ImageSequenceTable`

- `App`: Bootstrap the ReactJS application
- `MainRouter`: Define all the routes and the redirections
- `AllPhotos`: Will be used to display all the uploaded images by the user.
- `SelectedPhotos`: Will be used to display the user selected images by the user.
- `withSelectedImages`: is a HOC to provide all backend services related to selected images. (both `AllPhotos` and `SelectedPhotos` needs the same functionality. So this HOC is used to separate the common implementation.
- `ImageCard`: Used to display the images 
- `ImageSequenceTable`: Used to choose the order of the selected images. Drag and Drop feature enabled here.

