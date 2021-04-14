Explanation of application that is how code is working and how to deploy to google app engine.

* ### About java code
We have created servlet that call on post method when user click on start upload.
Below is the code of doPost method of servlet. It perform the task to select file(image) from machine and give it to google vision API to detect label related to that image with percentage. We have displayed that labels and percentage to JSP page using servlet's request object. 

```

package com.example.mySaasApplication;
import com.example.Entity.AnnotationEntity;
import com.google.appengine.api.search.query.ExpressionParser.str_return;
import com.google.appengine.api.utils.SystemProperty.Environment;
import com.google.cloud.vision.v1.AnnotateImageRequest;
import com.google.cloud.vision.v1.AnnotateImageResponse;
import com.google.cloud.vision.v1.BatchAnnotateImagesResponse;
import com.google.cloud.vision.v1.EntityAnnotation;
import com.google.cloud.vision.v1.Feature;
import com.google.cloud.vision.v1.Feature.Type;
import com.google.cloud.vision.v1.Image;
import com.google.cloud.vision.v1.ImageAnnotatorClient;
import com.google.protobuf.ByteString;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.Paths;
import java.util.ArrayList;
import java.util.List;
import java.util.stream.Collectors;
import java.io.File;
import java.io.FileInputStream;
import java.io.IOException;
import java.io.InputStream;

import javax.servlet.RequestDispatcher;
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import org.apache.commons.fileupload.FileItem;
import org.apache.commons.fileupload.FileItemFactory;
import org.apache.commons.fileupload.FileUploadException;
import org.apache.commons.fileupload.disk.DiskFileItemFactory;
import org.apache.commons.fileupload.servlet.ServletFileUpload;
import org.apache.commons.io.IOUtils;

@WebServlet(
    name = "HelloAppEngine",
    urlPatterns = {"/hello"}
)
public class HelloAppEngine extends HttpServlet {
 
	protected void doPost(HttpServletRequest req, HttpServletResponse resp) 
			throws ServletException, IOException {
		
		 ImageAnnotatorClient vision = ImageAnnotatorClient.create();
		  
			// upload file from browser
			  FileItemFactory itemfactory = new DiskFileItemFactory(); 
			  ServletFileUpload upload = new ServletFileUpload(itemfactory);
			  	  
				
				try {
					 List<FileItem> items  = upload.parseRequest(req);
					for(FileItem item:items){
					    						
					    String contentType = item.getContentType();
					    if(!contentType.equals("image/png") && !contentType.equals("image/jpeg") && !contentType.equals("image/jpg")){
					     System.out.println("only png, jpg or jpeg format image files supported ..... " + contentType);
					     continue;
					    }
					   InputStream inputstr = item.getInputStream();
					   byte[] data = IOUtils.toByteArray(inputstr);
					     
					   ByteString imgBytes = ByteString.copyFrom(data);
			      
			   // Builds the image annotation request
			      List<AnnotateImageRequest> requests = new ArrayList<>();
			      Image img = Image.newBuilder().setContent(imgBytes).build();
			      Feature feat = Feature.newBuilder().setType(Type.LABEL_DETECTION).build();
			      AnnotateImageRequest request =
			          AnnotateImageRequest.newBuilder().addFeatures(feat).setImage(img).build();
			      requests.add(request);
			      
			   // Performs label detection on the image file
			      BatchAnnotateImagesResponse response = vision.batchAnnotateImages(requests);
			      List<AnnotateImageResponse> responses = response.getResponsesList();
			      			     
			      for (AnnotateImageResponse res : responses) {
			        if (res.hasError()) {
			          System.out.format("Error: %s%n", res.getError().getMessage());
			          return;
			        }
			        
			        List<AnnotationEntity> labelList=new ArrayList<AnnotationEntity>();
				    
			        for (EntityAnnotation annotation : res.getLabelAnnotationsList()) {
			        	
			        	 AnnotationEntity lableEntity= new AnnotationEntity();
			        	 resp.setContentType("text/plain"); 
			        	 resp.setCharacterEncoding("UTF-8");
			        	 		       
										        							 
			        	 String label = annotation.getDescription();
			        	 float score = annotation.getScore()*100;
			        	 
			        	 lableEntity.setLabel(label);
			        	 lableEntity.setScore(String.valueOf(score));
			        	 
			        	 labelList.add( lableEntity);
			        
			        // print output to console.
			        	 annotation 
			        	 .getAllFields() 
			        	 .forEach((k, v) -> System.out.format("%s : %s%n",k, v.toString()));
							  
			        }
			      
			        if(null != labelList) {
		        		 req.setAttribute("labelList", labelList);
		        	 }
			        RequestDispatcher dispatcher = getServletContext().getRequestDispatcher("/labels.jsp");
		        	 try {
		                    dispatcher.forward(req, resp);
		                } catch (ServletException e) {
		                    e.printStackTrace();
		                } catch (IOException e) {
		                    e.printStackTrace();
		                }
		        	 
			       
			      }
				  	
				}
				} catch (FileUploadException e1) {
					// TODO Auto-generated catch block
					e1.printStackTrace();
				}
				 
					 
			}
	
  @Override
  public void doGet(HttpServletRequest req, HttpServletResponse resp) 
      throws IOException {

  }
  
}
```

* ###  Deploy this application to google app engine by following steps.
the link that we referred for this application is - https://cloud.google.com/vision/docs/quickstart-client-libraries 
 1. create project in GAE

   ![GAE project](https://github.com/AmiBhadani/ExerciseSaas/blob/main/Screenshots/GAE%20project.png)

 2. created app engine application

   ![App engine](https://github.com/AmiBhadani/ExerciseSaas/blob/main/Screenshots/app%20engine.png)

 3. enable API for google cloud vision API

   ![enable API](https://github.com/AmiBhadani/ExerciseSaas/blob/main/Screenshots/enable%20api1.png)

   ![enable api](https://github.com/AmiBhadani/ExerciseSaas/blob/main/Screenshots/enable%20API2.png)

   ![enable api](https://github.com/AmiBhadani/ExerciseSaas/blob/main/Screenshots/enable%20api3.png)


 4. create service account and key for application
   
    ![create service account](https://github.com/AmiBhadani/ExerciseSaas/blob/main/Screenshots/service%20account1.png)


 5. finally, deployed it to same GAE project from Eclipse IDE

