remember to 

       `@import "mobile" and "tablet" //custom styles// in your main.scss for your _mobile.scss and 
         _tablet.scss`
       
  for _mobile.scss

        ```
          @media only screen
             and (min-device-width: 320px)
             and (max-device-width: 568px)
             and (-webkit-min-device-pixel-ratio: 2) {
                     
             }
        ```
  for _tablet.scss

     ```
         @media only screen
              and (min-device-width: 768px)
              and (max-device-width: 1024px)
              and (-webkit-min-device-pixel-ratio:1) {

             }

    ```

