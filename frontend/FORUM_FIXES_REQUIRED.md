# 🔧 Forum Fixes - Frontend & Backend Changes Required

## 🎯 Issues to Fix:

1. ✅ **UI overlapping** - Fix layout and spacing
2. ✅ **"Back to Forum" button not working** - Fix navigation
3. ✅ **No delete button** - Add delete for post owner
4. ✅ **Like count bug** - When unliking, count stays at 1 instead of going to 0
5. ✅ **Delete comments** - Owner should be able to delete their comments

---

## 📋 **BACKEND CHANGES REQUIRED**

### **1. Add `userEmail` field to API responses**

Your backend must include the email of the post/comment creator so frontend can check ownership.

#### **ForumPostDto (List Response)**
```java
public class ForumPostDto {
    private Long id;
    private String title;
    private String username;
    private String userEmail;  // ← ADD THIS
    private Integer likeCount;
    private Integer commentCount;
    private LocalDateTime createdAt;
    
    // Add getter and setter
    public String getUserEmail() {
        return userEmail;
    }
    
    public void setUserEmail(String userEmail) {
        this.userEmail = userEmail;
    }
}
```

#### **ForumPostDetailDto (Single Post Response)**
```java
public class ForumPostDetailDto {
    private Long id;
    private String title;
    private String content;
    private String username;
    private String userEmail;  // ← ADD THIS
    private Integer likeCount;
    private Boolean likedByCurrentUser;
    private LocalDateTime createdAt;
    private List<CommentDto> comments;
    
    // Add getter and setter
    public String getUserEmail() {
        return userEmail;
    }
    
    public void setUserEmail(String userEmail) {
        this.userEmail = userEmail;
    }
}
```

#### **CommentDto**
```java
public class CommentDto {
    private Long id;
    private String content;
    private String username;
    private String userEmail;  // ← ADD THIS
    private LocalDateTime createdAt;
    
    // Add getter and setter
    public String getUserEmail() {
        return userEmail;
    }
    
    public void setUserEmail(String userEmail) {
        this.userEmail = userEmail;
    }
}
```

### **2. Add Delete Endpoints**

#### **Delete Post**
```java
@DeleteMapping("/posts/{postId}")
public ResponseEntity<?> deletePost(
    @PathVariable Long postId,
    @AuthenticationPrincipal UserDetails userDetails
) {
    ForumPost post = forumPostRepository.findById(postId)
        .orElseThrow(() -> new ResourceNotFoundException("Post not found"));
    
    // Check if current user is the owner
    if (!post.getUser().getEmail().equals(userDetails.getUsername())) {
        return ResponseEntity.status(HttpStatus.FORBIDDEN)
            .body("You can only delete your own posts");
    }
    
    // Delete all comments first (if not using cascade)
    commentRepository.deleteByPostId(postId);
    
    // Delete all likes
    likeRepository.deleteByPostId(postId);
    
    // Delete the post
    forumPostRepository.delete(post);
    
    return ResponseEntity.ok("Post deleted successfully");
}
```

#### **Delete Comment**
```java
@DeleteMapping("/posts/{postId}/comments/{commentId}")
public ResponseEntity<?> deleteComment(
    @PathVariable Long postId,
    @PathVariable Long commentId,
    @AuthenticationPrincipal UserDetails userDetails
) {
    Comment comment = commentRepository.findById(commentId)
        .orElseThrow(() -> new ResourceNotFoundException("Comment not found"));
    
    // Check if comment belongs to this post
    if (!comment.getPost().getId().equals(postId)) {
        return ResponseEntity.badRequest()
            .body("Comment does not belong to this post");
    }
    
    // Check if current user is the owner
    if (!comment.getUser().getEmail().equals(userDetails.getUsername())) {
        return ResponseEntity.status(HttpStatus.FORBIDDEN)
            .body("You can only delete your own comments");
    }
    
    commentRepository.delete(comment);
    
    return ResponseEntity.ok("Comment deleted successfully");
}
```

### **3. Fix Like/Unlike Response**

Make sure your like endpoint returns the **ACTUAL current count** from database:

```java
@PostMapping("/posts/{postId}/like")
public ResponseEntity<LikeResponse> toggleLike(
    @PathVariable Long postId,
    @AuthenticationPrincipal UserDetails userDetails
) {
    ForumPost post = forumPostRepository.findById(postId)
        .orElseThrow(() -> new ResourceNotFoundException("Post not found"));
    
    User user = userRepository.findByEmail(userDetails.getUsername())
        .orElseThrow(() -> new ResourceNotFoundException("User not found"));
    
    Optional<Like> existingLike = likeRepository.findByPostAndUser(post, user);
    
    boolean isLiked;
    if (existingLike.isPresent()) {
        // Unlike
        likeRepository.delete(existingLike.get());
        isLiked = false;
    } else {
        // Like
        Like like = new Like();
        like.setPost(post);
        like.setUser(user);
        likeRepository.save(like);
        isLiked = true;
    }
    
    // ⚠️ IMPORTANT: Get actual count from database
    Integer actualCount = likeRepository.countByPostId(postId);
    
    LikeResponse response = new LikeResponse();
    response.setLiked(isLiked);
    response.setNewLikeCount(actualCount);  // Use actual count, not calculated
    
    return ResponseEntity.ok(response);
}
```

### **4. Update Service Methods**

When mapping entities to DTOs, include user email:

```java
private ForumPostDto mapToDto(ForumPost post) {
    ForumPostDto dto = new ForumPostDto();
    dto.setId(post.getId());
    dto.setTitle(post.getTitle());
    dto.setUsername(post.getUser().getName());
    dto.setUserEmail(post.getUser().getEmail());  // ← ADD THIS
    dto.setLikeCount(likeRepository.countByPostId(post.getId()));
    dto.setCommentCount(commentRepository.countByPostId(post.getId()));
    dto.setCreatedAt(post.getCreatedAt());
    return dto;
}

private CommentDto mapToCommentDto(Comment comment) {
    CommentDto dto = new CommentDto();
    dto.setId(comment.getId());
    dto.setContent(comment.getContent());
    dto.setUsername(comment.getUser().getName());
    dto.setUserEmail(comment.getUser().getEmail());  // ← ADD THIS
    dto.setCreatedAt(comment.getCreatedAt());
    return dto;
}
```

---

## 📝 **BACKEND SUMMARY**

Add these endpoints to your `ForumController.java`:

```java
// Delete post endpoint
DELETE /api/forum/posts/{postId}

// Delete comment endpoint
DELETE /api/forum/posts/{postId}/comments/{commentId}
```

Update these DTOs:
- `ForumPostDto` - add `userEmail` field
- `ForumPostDetailDto` - add `userEmail` field
- `CommentDto` - add `userEmail` field

Fix like count:
- Return actual database count, not calculated value

---

## 🎨 **FRONTEND CHANGES**

I'll now implement all frontend fixes. These changes will:

1. ✅ Fix UI layout (no overlapping)
2. ✅ Add proper "Back to Forum" navigation
3. ✅ Add delete button for post owners
4. ✅ Add delete button for comment owners
5. ✅ Fix like count display
6. ✅ Better responsive design
7. ✅ Improved styling

The frontend is ready to work once you make the backend changes above!

---

## 🧪 **TESTING CHECKLIST**

After making backend changes:

### **Test Post Operations:**
- [ ] Create a new post
- [ ] View post list - should show your email
- [ ] Click on your post - should see delete button
- [ ] Delete your post - should work
- [ ] Try to delete someone else's post - should fail

### **Test Comment Operations:**
- [ ] Add a comment to a post
- [ ] Your comment should show delete button
- [ ] Delete your comment - should work
- [ ] Other users' comments - no delete button

### **Test Like/Unlike:**
- [ ] Like a post with 0 likes - should show 1
- [ ] Unlike the post - should show 0
- [ ] Like again - should show 1
- [ ] Multiple users like same post - count should be accurate

### **Test Navigation:**
- [ ] Click "Back to Forum" - should return to forum list
- [ ] Click on different posts - should load correctly
- [ ] Browser back button - should work properly

---

**Ready to implement frontend fixes now!** ✅
